---
name: shared-server-browser
description: >
  Подключение к общему Chrome Александра на VPS через Tailscale и cdp-guard
  (только http://127.0.0.1:9226, никогда сырой порт 9225 и никогда встроенный
  браузер OpenHands). Использовать, когда Александр пишет «открой наш общий
  браузер на сервере», «серверный браузер», «браузер на сервере» или даёт
  задачу по Taobao / AliExpress / кабинету продавца.
triggers:
  - "серверный браузер"
  - "общий браузер"
  - "браузер на сервере"
  - "браузер"
  - taobao
  - "таобао"
  - aliexpress
  - "алиэкспресс"
---

# Общий серверный браузер Александра

Если Александр пишет «открой наш общий браузер на сервере», «серверный браузер» или даёт задачу по Taobao / AliExpress — работай ТОЛЬКО в его общем Chrome на VPS через http://127.0.0.1:9226 (cdp-guard). Свои вкладки видны ему в VNC.

## Нельзя
- встроенный браузер OpenHands и свой Chromium/Playwright-браузер;
- порт 9225 (сырой Chrome) и любой обход guard;
- покупки, корзина, оплата, Alipay, привязка карт;
- трогать вкладки Александра (закрывать, перезагружать, переходить, кликать, печатать);
- открывать taobao_cookies.json; печатать TS_AUTHKEY, пароли и ключи;
- перезапускать Chrome, Tailscale или прокси на сервере.

Не больше 2 своих вкладок. В конце закрой их, если он не просил оставить. Капчи и входы проходит только он: остановись и попроси пройти в VNC. Вопросы продавцам можно. Данные не выдумывай.

## Подключение (новый sandbox)

Сначала: `curl -s -m5 http://127.0.0.1:9226/json/version`
Если отвечает Chrome — Tailscale не поднимай, сохрани хелпер в /tmp/cdp_cloud.py и работай.

Иначе TS_AUTHKEY из Settings → Secrets. Если ключ не подходит — остановись и напиши Александру, новый не создавай. В `tailscale up` не ставить `--ephemeral`. Хост `openhands-cloud`; суффикс `-1` от Tailscale — нормально.

```bash
command -v socat >/dev/null || { apt-get update -y && apt-get install -y socat; }
mkdir -p /tmp/ts && cd /tmp/ts
if ! command -v tailscaled >/dev/null; then
  V=$(curl -fsSL https://pkgs.tailscale.com/stable/ | grep -o 'tailscale_[0-9.]*_amd64.tgz' | head -1)
  curl -fsSL https://pkgs.tailscale.com/stable/$V | tar xz --strip-components=1
  export PATH=/tmp/ts:$PATH
fi
nohup tailscaled --tun=userspace-networking \
  --socks5-server=localhost:1055 \
  --outbound-http-proxy-listen=localhost:1056 \
  --socket=/tmp/ts/tailscaled.sock --state=mem: >/tmp/ts/tailscaled.log 2>&1 &
sleep 3
tailscale --socket=/tmp/ts/tailscaled.sock up --auth-key="$TS_AUTHKEY" --hostname=openhands-cloud --accept-dns=false
# основной способ (HTTP CONNECT-прокси tailscaled; он сработал в облаке):
nohup socat TCP-LISTEN:9226,fork,reuseaddr,bind=127.0.0.1 \
  PROXY:localhost:100.122.72.101:9226,proxyport=1056 >/tmp/ts/socat.log 2>&1 &
# запасной: SOCKS5
# nohup socat TCP-LISTEN:9226,fork,reuseaddr,bind=127.0.0.1 \
#   SOCKS5-CONNECT:127.0.0.1:1055:100.122.72.101:9226 >/tmp/ts/socat.log 2>&1 &
curl -s -m10 http://127.0.0.1:9226/json/version   # Browser: Chrome/...
```

Не использовать Playwright `connect_over_cdp`: он шлёт `Browser.setDownloadBehavior`, guard отвечает `cdp-guard: browser-write`. Только хелпер. Сохрани блок ниже как `/tmp/cdp_cloud.py` (`pip install websockets requests`).

```python
#!/usr/bin/env python3
"""Minimal CDP client for the guarded browser on the VPS (via http://localhost:9226).
pip install websockets requests.  Only ever works with tabs YOU open here.
Usage:  python cdp_cloud.py demo
        or: from cdp_cloud import Tab; t = Tab.open('https://example.com'); ...; t.close()
"""
import asyncio, json, base64, sys, requests, websockets
BASE = "http://localhost:9226"

class Tab:
    def __init__(self, tid): self.tid = tid; self.n = 0
    @classmethod
    def open(cls, url="about:blank"):
        ver = requests.get(f"{BASE}/json/version", timeout=10).json()
        async def go():
            async with websockets.connect(ver["webSocketDebuggerUrl"], max_size=None) as ws:
                await ws.send(json.dumps({"id": 1, "method": "Target.createTarget", "params": {"url": url}}))
                while True:
                    r = json.loads(await ws.recv())
                    if r.get("id") == 1: return r["result"]["targetId"]
        return cls(asyncio.run(go()))
    def _cmd(self, method, params=None):
        async def go():
            async with websockets.connect(f"ws://localhost:9226/devtools/page/{self.tid}", max_size=None) as ws:
                await ws.send(json.dumps({"id": 1, "method": method, "params": params or {}}))
                while True:
                    r = json.loads(await asyncio.wait_for(ws.recv(), 30))
                    if r.get("id") == 1:
                        if "error" in r: raise RuntimeError(r["error"])
                        return r["result"]
        return asyncio.run(go())
    def goto(self, url): return self._cmd("Page.navigate", {"url": url})
    def eval(self, js): return self._cmd("Runtime.evaluate", {"expression": js, "returnByValue": True})["result"].get("value")
    def text(self): return self.eval("document.title+'\\n'+location.href+'\\n'+(document.body.innerText||'').slice(0,20000)")
    def click_xy(self, x, y):
        for t in ("mousePressed", "mouseReleased"):
            self._cmd("Input.dispatchMouseEvent", {"type": t, "x": x, "y": y, "button": "left", "clickCount": 1})
    def click(self, css):
        r = self.eval(f"(()=>{{const e=document.querySelector({json.dumps(css)});if(!e)return null;e.scrollIntoView({{block:'center'}});const b=e.getBoundingClientRect();return [b.x+b.width/2,b.y+b.height/2]}})()")
        if not r: raise RuntimeError("selector not found: " + css)
        self.click_xy(*r)
    def type(self, s): self._cmd("Input.insertText", {"text": s})
    def shot(self, path="shot.png"):
        open(path, "wb").write(base64.b64decode(self._cmd("Page.captureScreenshot", {"format": "png"})["data"])); return path
    def close(self): requests.get(f"{BASE}/json/close/{self.tid}", timeout=10)

if __name__ == "__main__":
    t = Tab.open("https://example.com"); import time; time.sleep(2)
    print(t.text()[:200]); t.click("a"); time.sleep(3); print(t.eval("location.href")); t.shot(); t.close(); print("ok")
```

```python
import sys; sys.path.insert(0, '/tmp')
from cdp_cloud import Tab
t = Tab.open('https://www.taobao.com')  # только своя вкладка
print(t.text()[:500]); t.click('css'); t.type('текст'); t.shot('/tmp/shot.png'); t.close()
```

Чтение вкладок Александра (только чтение): `/safe/text/<id>`, `/safe/screenshot/<id>`, `/safe/links/<id>` на http://127.0.0.1:9226; id в `/json/list`.
