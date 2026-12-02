# Лендинг №1 — «фреска на стену» (Manteo)

**Живой адрес:** https://manteo-freski.github.io/freska-na-stenu/
**Репо:** github.com/manteo-freski/freska-na-stenu (ветка main, GitHub Pages legacy, публичное)
**Хостинг:** GitHub Pages, 0 ₽.
Аккаунт был переименован 02.12.2026 (teomanmanteo27 → manteo-freski); старый Pages-адрес больше не отвечает (404), все ссылки внутри сайта ведут на новый хост.

Замер 02.12.2026 (маршрут хаба, Москва): HTML 766–1488 ms, styles.css 294 ms, robots 242 ms, sitemap 244 ms. С мобильного канала владельца грузит (проверено владельцем).

Основа — фронт владельца (../../ads/_extra/delegate/answers/landing1-2/), правки и их основания: ../DECISIONS.md.

## Заполнено
- Телефон +7 903 013-36-69 (tel: ×6), WhatsApp wa.me/79030133669, Telegram t.me/+79030133669 — подтверждены владельцем
- Бренд **Manteo** — подтверждён владельцем 02.12.2026
- Цена «от 15 000 ₽»
- Web3Forms access key + тема письма со служебным маркером «🟠🟠🟠 …» (фильтр почты, решение владельца)
- **Яндекс.Метрика 114836853** в конце <head>, webvisor/clickmap/trackLinks включены
- Цели в коде: `form_sent` (успешная отправка), `contact_click` (телефон/WhatsApp/Telegram)
- honeypot-поле botcheck (для ботов ловушка не считается конверсией)
- canonical / og:url / JSON-LD url / robots.txt / sitemap.xml → https://manteo-freski.github.io/freska-na-stenu/
- Email получателя в код страницы **не** вставлен (анти-сбор); резерв формы — телефон/WhatsApp/Telegram

## Осталось
1. **Проверка формы в реальном браузере** (отправить одну тестовую заявку и посмотреть письмо). Из контейнера проверить нельзя: api.web3forms.com за Cloudflare, POST без JS даёт 403. Если браузер тоже упирается в challenge — план-Б: свой POST-эндпоинт на Yandex Cloud Function.
2. **Создать JS-цели в настройках Метрики:** `form_sent` и `contact_click` (без них события из кода не считаются).
3. **Яндекс.Webmaster:** добавить сайт, подтвердить владение, отправить sitemap.xml.
4. **3–4 своих фото** вместо SVG-слотов в #projects (подсказки <img ...> стоят комментариями; alt переписать под реальное).
5. **Реальные цены проектов** (4 места «по размеру стены» — TODO-комментарии).
6. og:image — добавить, когда будет обложка 1200×630.
7. Покупка домена (не .ru/.рф/.su) → патч canonical/og/robots/sitemap на новый хост.

## Как обновлять
```bash
# локальная ветка называется master, удалённая — main
git add -A && git commit -m "…"
git push origin master:main   # Pages перестраивается ~30–60 s
```
Токен в `origin` не записан (проверено: в .git/config его нет) — при необходимости подставляй в URL push-команды.
