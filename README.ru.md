<h1 align="center">MyAppVPN</h1>

<p align="center"><b>VPN-клиент Xray / VLESS для Android, который сам находит рабочий сервер.</b></p>

<p align="center">
  <a href="README.md">English</a> · <b>Русский</b> · <a href="README.fa.md">فارسی</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.kk.md">Қазақша</a> · <a href="README.uz.md">Oʻzbekcha</a>
</p>

<p align="center">
  <a href="https://github.com/indelingDanil/MyAppVPN/releases/latest"><img src="https://img.shields.io/github/v/release/indelingDanil/MyAppVPN?label=release" alt="Последний релиз"></a>
  <a href="https://github.com/indelingDanil/MyAppVPN/releases"><img src="https://img.shields.io/github/downloads/indelingDanil/MyAppVPN/total?label=downloads" alt="Скачивания"></a>
  <a href="https://github.com/indelingDanil/MyAppVPN-CodeBase"><img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="Лицензия GPL-3.0"></a>
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white" alt="Android 8.0+">
  <a href="https://indelingdanil.github.io/MyAppVPN/"><img src="https://img.shields.io/badge/website-indelingdanil.github.io%2FMyAppVPN-4D8DFF" alt="Website"></a>
  <a href="https://t.me/myappvpn_dprog"><img src="https://img.shields.io/badge/Telegram-channel-26A5E4?logo=telegram&logoColor=white" alt="Telegram-канал"></a>
</p>

## Что это

MyAppVPN — клиент Xray / VLESS для Android. Нажимаете одну кнопку — приложение само находит рабочий сервер, подключается и на лету переключается на другой, если текущий заблокировали. Серверы берутся из открытых списков и из собственной автообновляемой подписки [MyAppVPN-subs](https://github.com/indelingDanil/MyAppVPN-subs). Если обычные серверы не проходят (например, на мобильном интернете с «белыми списками»), есть режим **OpenFlux** — свой выход на обычном веб-хостинге.

Личный проект с открытым кодом: не стартап, без инвесторов и без телеметрии. Уже более 30 000 скачиваний.

## Скриншоты

<p align="center">
  <img src="docs/screenshots/home-dark.png" width="200" alt="Главная">
  <img src="docs/screenshots/servers.png" width="200" alt="Серверы">
  <img src="docs/screenshots/settings.png" width="200" alt="Настройки">
  <img src="docs/screenshots/stats.png" width="200" alt="Статистика">
  <img src="docs/screenshots/home-light.png" width="200" alt="Светлая тема">
</p>

## Возможности

- **Авто-режим** — одна кнопка: приложение само находит рабочий сервер и подключается.
- **Встроенный балансировщик** — проверяет серверы по **реальной доступности Telegram** (а не просто пингом) и держит самый быстрый рабочий.
- **Бесшовное переключение** — если сервер заблокировали, трафик уходит через другой без переподключения.
- Переключатель **Авто / Вручную** — можно выбрать сервер самому, переключение на лету.
- **Фильтр стран** — российские серверы исключены по умолчанию (задержка низкая, но Telegram/YouTube оттуда не работают); настраивается.
- Список серверов обновляется сам в фоне (zieng2/wl, igareck, MyAppVPN-subs).
- **Раздельное туннелирование** — выбираете приложения, которые идут мимо VPN, или обратный режим «Только выбранные через VPN».
- **Свои DNS** — Cloudflare, Google, Quad9, AdGuard, Яндекс или любой свой (DoH / обычный), запросы идут через туннель.
- **Обход DPI (фрагментация TLS)** — отдельная настройка, по умолчанию выключена.
- **Протоколы:** VLESS (REALITY / TLS), Hysteria2, Trojan, Shadowsocks; подписки — списком ссылок или в формате Xray JSON (как у Happ / Remnawave).
- **«Российские приложения без VPN»** — один переключатель: банки, Госуслуги, Яндекс, маркетплейсы и российские сайты идут напрямую; по умолчанию выключен, приложения можно снять галочками.
- **OpenFlux (Beta)** — свой выход на обычном веб-хостинге, ссылки `openflux://`, диагностика подключения.
- **Раздача через точку доступа** — HTTP-прокси и SOCKS5 с паролем, с пошаговой инструкцией.
- **Kill switch**, **Always-on VPN** и автоподключение при загрузке телефона; свои подписки — в Настройки → Подписки.
- Статистика трафика в реальном времени, «стеклянный» дизайн, **светлая и тёмная темы**, интерфейс на русском и английском (по языку системы).

## Скачать

👉 **[Последняя версия APK — Releases](https://github.com/indelingDanil/MyAppVPN/releases/latest)**

Какой файл качать (Android 8.0 или новее):

| Файл | Для чего |
|---|---|
| `my-app-vpn-…-arm64.apk` | Большинство телефонов, приставки и телевизоры на Android TV |
| `my-app-vpn-…-arm32.apk` | 32-битный Android: бюджетные и старые модели (например, Samsung Galaxy A01 / A10 / A20 / A30, серии J и M). Берите его, если arm64 пишет «Приложение не установлено» |

При установке разрешите установку из неизвестных источников — это обычная процедура для любого APK не из Play Store. Обновление ставится поверх старой версии, настройки сохраняются.

## Быстрый старт

1. Скачайте и установите APK.
2. Откройте приложение и нажмите **ПОДКЛЮЧИТЬ**.
3. Дождитесь «Поиск рабочего сервера…» → «Защищено». Готово.

Чтобы выбрать сервер вручную — переключатель **⚡ Авто | 📍 Вручную** на главном экране или вкладка **Серверы**.

## OpenFlux

OpenFlux (Beta) — для сетей, где обычные VLESS-серверы блокируются: приложение пускает трафик через **ваш собственный выход на обычном веб-хостинге**, а сессии переживают обрывы связи. К любой ноде OpenFlux можно подключиться и по ссылке `openflux://`. Инструкция по настройке — в ветке [`openflux-exit`](https://github.com/indelingDanil/MyAppVPN/tree/openflux-exit).

## Своя подписка: MyAppVPN-subs

[MyAppVPN-subs](https://github.com/indelingDanil/MyAppVPN-subs) — бот на GitHub Actions: сам находит публичные VLESS-подписки, выкидывает удалённые и заброшенные источники, раз в 3 часа собирает и проверяет серверы, оставляет только REALITY / TLS и публикует очищенный список с флагами стран. В приложение он встроен как «MyAppVPN (авто-сбор)» (отключается в Настройки → Подписки). Ссылка для других клиентов (v2rayNG, Hiddify и т.п.):

```
https://cdn.jsdelivr.net/gh/indelingDanil/MyAppVPN-subs@output/vless.txt
```

Зеркала, списки по странам и статистика — в [README репозитория](https://github.com/indelingDanil/MyAppVPN-subs#readme).

## Вопросы и ответы

**При установке пишет «Приложение не установлено».**
У вас 32-битный Android — скачайте APK `arm32`.

**Подключается, но сайты не открываются.**
Выберите другой сервер в ручном режиме или вернитесь в Авто. Не помогло — включите **«Обход DPI (фрагментация TLS)»** в Настройки → Подключение.

**Мобильный интернет пускает только на сайты из «белого списка».**
В таких сетях обычные серверы часто не работают. Используйте OpenFlux со своим выходом; кнопка **«Диагностика подключения»** на экране OpenFlux покажет, какие сервисы доступны и похоже ли это на режим «белых списков».

**Это безопасно?**
В приложении нет телеметрии, код открыт. Но бесплатные публичные серверы держат неизвестные люди — не передавайте через них ничего ценного.

**Как пустить банковское приложение мимо VPN?**
Настройки → Выбор приложений → отметьте нужные. Или включите режим «Только выбранные через VPN» и отметьте те, что должны идти через туннель.

**Будет ли версия для iOS?**
Пока нет. Донаты идут на Mac — если накоплю, попробую сделать версию и для iPhone.

## Поддержать проект

Планирую и дальше обновлять приложение: чинить ошибки и добавлять новое. Если оно оказалось полезным — буду рад донату: коплю на Mac, чтобы попробовать сделать версию для iOS. Уже более 30 000 скачиваний — спасибо всем, кто пользуется ❤️

👉 [Задонатить через CloudTips (RUB)](https://pay.cloudtips.ru/p/8c90d7a5)

👉 USDT (TON): `UQBi78BaJNXuEXHrP-OhuFAIf29yvpIo1s2agHiTQPB-xWbE`

👉 USDT (TRC20): `TYaGhM39zKXS3g177R6VvBhNLkbsFgYAHj`

👉 BTC (BTC): `bc1qjrtd68le7dcd2h2psqcgmp4nvcp9p092m7ew8z`

👉 USDT (BEP20): `0xB65bb82aB8f85db12b3DEfebE2a4a0b210f097d6`

Помочь можно и иначе: отчёты об ошибках → [#4](https://github.com/indelingDanil/MyAppVPN/issues/4), идеи → [#5](https://github.com/indelingDanil/MyAppVPN/issues/5), пообщаться → [#6](https://github.com/indelingDanil/MyAppVPN/issues/6), или просто поставьте репозиторию ⭐. Новости о релизах — в [Telegram-канале](https://t.me/myappvpn_dprog).

## Исходный код

Код приложения открыт под **GPL-3.0**: [indelingDanil/MyAppVPN-CodeBase](https://github.com/indelingDanil/MyAppVPN-CodeBase). История версий — [CHANGELOG.md](CHANGELOG.md) (на английском).

## Дисклеймер

> ⚠️ Это **учебный** проект — сделан в образовательных и исследовательских целях. Автор **не несёт ответственности** за то, как вы используете приложение. Помните: в РФ VPN-сервисы для обхода блокировок ограничены законом и могут считаться незаконными. Используете на свой страх и риск.

## Благодарности

- **[zieng2/wl](https://github.com/zieng2/wl)** — без этого источника серверов приложения бы просто не существовало. Человек в одиночку поддерживает актуальный список рабочих VLESS-серверов 24/7, бесплатно, для всех. Герой без плаща.
- **[igareck/vpn-configs-for-russia](https://github.com/igareck/vpn-configs-for-russia)** — ещё один источник серверов.
- **[p1neappleXpress/OpenFlux](https://github.com/p1neappleXpress/OpenFlux)** — исходное ядро OpenFlux (GPL-3.0).
- **[XTLS/Xray-core](https://github.com/XTLS/Xray-core)** и **[xjasonlyu/tun2socks](https://github.com/xjasonlyu/tun2socks)** — движок под капотом.
- **Claude (Anthropic)** — помогал с разработкой на протяжении всего проекта 🤖 Да, я использую ИИ в разработке. Нет, я не вайбкодер — я программист, который просто очень часто советуется с роботом. Это как Stack Overflow, только вкладка с вопросом не закрывается через пять лет. Разница с вайбкодингом принципиальная, я настаиваю.
