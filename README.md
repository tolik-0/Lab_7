# Lab 7 – Vue приклади

Потрібен Node.js (версія 16+). Для проєктів на CLI виконайте `npm install` у їхніх теках.

## 1) moon_travel_html (Vue через CDN)
- Файл: `moon_travel_html/index.html`.
- Запуск: відкрити файл у браузері (або підняти статичний сервер).
- Функціонал: список пропозицій подорожі на Місяць, кнопки бронювання, форма з обробкою подій, відображення обраної пропозиції та підтвердження.

## 2) app_hello_my_friend_vuejs (Vue CLI структура)
- Файли: `package.json`, `src/main.js`, `src/App.vue`.
- Запуск:
  ```bash
  cd Lab_7/app_hello_my_friend_vuejs
  npm install
  npm run serve     # dev-сервер
  ```
- Перегляд: http://localhost:8080 — повідомлення «Привіт, мій друже!».

## 3) app_todo_list_vuejs (Vue CLI структура)
- Файли: `package.json`, `public/index.html` (підключає Bootstrap), `src/main.js`, `src/App.vue`.
- Запуск:
  ```bash
  cd Lab_7/app_todo_list_vuejs
  npm install
  npm run serve
  ```
- Перегляд: http://localhost:8080 — to-do список з додаванням, позначенням виконання, лічильником і локальним збереженням.

## Базові команди
- Встановити залежності: `npm install`
- Dev-сервер: `npm run serve`
- Прод-збірка: `npm run build`
- Зупинка сервера: `Ctrl+C`
