---
name: captcha-handoff
description: >
  Капчи и экраны входа на Taobao, AliExpress и подобных сайтах бот
  не решает: останавливается, пишет Александру в чат и ждёт, пока
  он пройдёт проверку в VNC, затем продолжает с того же места.
triggers:
  - "капча"
  - captcha
  - "слайдер"
  - punish
  - x5sec
  - baxia
  - "проверка"
  - "чаты taobao"
  - "чат продавца"
  - "сообщения taobao"
  - "написать продавцу"
  - "продавец taobao"
  - "mobile taobao"
  - "m.taobao"
---

# Капча: остановиться и передать Александру

Капчи, слайдеры («нажмите и перетащите») и экраны входа проходит только Александр в VNC. Работа через `/tmp/cdp_cloud.py` из навыка shared-server-browser (`Tab`, `t.eval`, `t.text`, `t.shot`) и только со своей вкладкой.

## Нельзя

- двигать слайдер мышью или через CDP (drag, `Input.dispatchMouseEvent` по ползунку);
- сервисы разгадывания (2captcha и аналоги) и скрипты обхода;
- менять IP, прокси, VPN, ставить «stealth»-патчи браузера;
- копировать cookies и открывать `taobao_cookies.json`;
- писать в чат ссылку или пароль VNC (их у бота нет, Александр их знает).

## Как распознать

Перед действием и после перехода проверь URL и DOM через `t.eval` (`Runtime.evaluate`), без перезагрузки. Это капча или стена входа, если верно любое:

1. В `location.href` есть `punish`, `_____tmd_____`, `x5sec`, `login.taobao.com`, `baxia` или `captcha`.
2. В тексте страницы (`document.body.innerText`) есть «нажмите и перетащите», «нажмите и удерживайте», «перетащите», «滑动», «请按住», «slide to verify», «unusual traffic», «security check».
3. В DOM есть слайдер или диалог: классы/id с `nc_`, `nc-`, `baxia`, `baxia-dialog`, `captcha`, `slider-verify`; iframe, в `src` которого есть `punish`, `captcha` или `x5sec`.

Проверка — JS из скрипта ниже: `t.eval(JS)` вернул `true`.

## Что делать

1. Сразу прекратить клики, ввод и переходы на этой вкладке. Чужие вкладки не трогать.
2. Снимок только своей вкладки: `t.shot('/tmp/captcha.png')`.
3. Написать Александру в чат (заголовок и URL из `t.eval("document.title+'\\n'+location.href")`), без ссылки и пароля VNC:

   «Капча на вкладке «<заголовок>» (<url>). Пройдите её в VNC, я жду и продолжу сам.»

4. Запустить ожидание, вкладку не перезагружая и не закрывая. Когда маркеры пропадут — заново прочитать состояние (`t.text()` / `t.eval`), без лишнего `goto`/`reload`, и продолжить с того же шага.
5. Если за ~15 минут капча не исчезла: написать Александру, что время вышло, остановить эту подзадачу и заняться работой без этого сайта.

Скрипт `/tmp/wait_captcha.py`, аргумент — `t.tid`:

```python
#!/usr/bin/env python3
import sys, time
sys.path.insert(0, "/tmp")
from cdp_cloud import Tab
JS = r"""(() => {
  const u=(location.href||'').toLowerCase();
  if (/(punish|_____tmd_____|x5sec|login\.taobao\.com|baxia|captcha)/.test(u)) return true;
  const t=((document.body&&document.body.innerText)||'').toLowerCase();
  if (/(нажмите и перетащите|нажмите и удерживайте|перетащите|滑动|请按住|slide to verify|unusual traffic|security check)/.test(t)) return true;
  return !!document.querySelector('[class*="nc_"],[class*="nc-"],[class*="baxia"],.baxia-dialog,[class*="captcha"],[id*="captcha"],[class*="slider-verify"],iframe[src*="punish"],iframe[src*="captcha"],iframe[src*="x5sec"]');
})()"""
t = Tab(sys.argv[1]); end = time.time() + 15*60
while time.time() < end:
    time.sleep(25)
    try:
        if not t.eval(JS):
            print("CLEAR"); print(t.text()[:2000]); sys.exit(0)
    except Exception as e:
        print("ERR", e)
print("TIMEOUT"); sys.exit(2)
```

Запуск: `python3 /tmp/wait_captcha.py <targetId>` (0 — продолжать, 2 — таймаут).

## Как реже попадать на капчу

- На капризном сайте (Taobao, AliExpress) — одна своя вкладка, без пачки параллельных страниц.
- Темп как у человека: пауза 5–15 с между переходами, не больше 3–4 страниц в минуту.
- Без циклов перезагрузки и обновления «на всякий случай». Сессию не сбрасывать.
- Вкладки Александра не закрывать, не перезагружать и не менять в них адрес. Chrome не перезапускать.
- Если капча на сайте всплыла больше двух раз за короткое время (~15 минут) — пауза по этому сайту на 30–60 минут и сообщение Александру.

## Taobao: только серверный браузер Александра и только ПК-версия

Где работать:
- Taobao открывать ТОЛЬКО в общем Chrome Александра на сервере через http://127.0.0.1:9226 (навык shared-server-browser). Там его вход в аккаунт, и Taobao ему доверяет.
- Нельзя свой встроенный браузер OpenHands, свой headless Chrome, Playwright/Selenium, curl/requests к страницам Taobao. Из «своей» среды Taobao сразу даёт капчу.

Какая версия:
- Только ПК-версия: `https://www.taobao.com/`, `https://item.taobao.com/item.htm?id=…`, `https://detail.tmall.com/item.htm?id=…`, `https://s.taobao.com/search?q=…`, магазины `*.taobao.com`.
- Нельзя мобильные адреса: `m.taobao.com`, `h5.m.taobao.com`, `market.m.taobao.com` (в том числе `…/app/im/chat…`), `main.m.taobao.com`, `m.intl.taobao.com`, `h5api.m.taobao.com`, ссылки `a.m.taobao.com`, `tb.cn`/`e.tb.cn` (если такую прислали — взять из неё `id` товара и открыть `item.taobao.com/item.htm?id=<id>`).
- Не включать мобильную эмуляцию: никаких `Emulation.setUserAgentOverride`, `Emulation.setDeviceMetricsOverride`, `Emulation.setTouchEmulationEnabled`, смены User-Agent.

## Чаты с продавцами: открывать значком и НЕ закрывать

1. В своей вкладке открыть ПК-страницу товара (или `https://www.taobao.com/`) и дождаться загрузки.
2. Чтобы написать продавцу — на странице товара нажать его кнопку связи (旺旺 / 联系客服 / 客服). Общий список чатов — значок чата (сообщений) у правого края страницы. Клик через CDP по координатам элемента (`Input.dispatchMouseEvent`), не переходом по URL и не собранной вручную ссылкой.
3. Окно/вкладку чата с продавцом НЕ закрывать: ни после отправки вопроса, ни при ожидании ответа. Александр читает ответы в этих чатах сам. Закрывать можно только свою вкладку с карточкой товара, если она больше не нужна.
4. Если в чате всплыла капча — окно не закрывать и ползунок не трогать: остановиться и позвать Александра, как описано выше («Что делать»).
