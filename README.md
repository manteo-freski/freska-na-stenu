# Лендинг №1 — «фреска на стену»

Статический сайт: index.html + styles.css + robots.txt + sitemap.xml. 0 внешних шрифтов и JS-зависимостей.

## TODO перед публикацией (владелец)
1. Телефон: заменить +7 999 000-00-00 на новый номер (6 мест в HTML).
2. Цена «от 15 000 ₽»: заменить на реальный минимум (title, hero, FAQ, JSON-LD).
3. Email получателя: сейчас freski-expert@ya.ru в mailto-fallback — решить, чей email (бренд не упоминается на странице).
4. Web3Forms: создать ключ на web3forms.com → заменить KEY = "..." в <script>.
5. Метрика: создать счётчик → раскомментировать блок в <head>, вписать ID.
6. Фото: заменить 3 SVG-слоты в #works на свои фото (alt описательный).
7. Canonical/sitemap/robots: заменить freski-land.github.io на фактический домен после деплоя.

## Деплой
git push в GitHub Pages (или GitLab Pages) — см. ../DECISIONS.md.
