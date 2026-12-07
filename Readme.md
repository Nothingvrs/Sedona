> Проект в портфолио: [Роман Верещагин — сайт-резюме](https://nothingvrs.github.io/resume-site/)

# Sedona — туристический сайт

Промо-сайт городка Седона (Аризона): главная страница с пятью причинами посетить город, поиск гостиницы, каталог отелей с фильтрами и страницы отелей.

**Демо:** <https://nothingvrs.github.io/Sedona/>

| Главная | Каталог отелей | Страница отеля |
| --- | --- | --- |
| ![Главная](screenshots/sedona-index-1200.png) | ![Каталог](screenshots/sedona-hotels-1200.png) | ![Отель](screenshots/hotel-amararesort-1200.png) |

## Стек

- HTML5, CSS (normalize.css + авторская вёрстка)
- Ванильный JS: модальное окно поиска, валидация формы, сохранение данных в localStorage
- Шрифты PT Sans (Google Fonts)

## Страницы

- `index.html` — главная: баннер, 5 причин посетить Седону, форма поиска гостиницы с датами, карта штата
- `catalog.html` — каталог: фильтры (инфраструктура, тип жилья, стоимость), сортировка, карточки отелей
- `hotels-amararesort.html`, `hotels-desertquail.html`, `hotels-villaspocodiablo.html` — страницы отелей с описанием и бронированием

## Что реализовано

- Семантическая вёрстка двух макетов: промо-страница и каталог
- Форма поиска: чекбоксы, ползунок стоимости, календари дат, счётчики гостей
- Фильтры каталога и карточки отелей со звёздами и рейтингом
- Модальное окно поиска (JS), валидация формы, сохранение значений в localStorage

## Структура

```
index.html, catalog.html, hotels-*.html   страницы
css/    normalize.min.css, styles.css / styles.min.css
js/     script.js / script.min.js
img/    изображения
screenshots/   скриншоты для README
```

## Запуск

Сайт статический — достаточно открыть `index.html` в браузере.

## Учебный проект

Курс «[Профессиональный HTML и CSS](https://htmlacademy.ru/intensive/htmlcss)», уровень 1, HTML Academy.
Автор: [Роман Верещагин](https://github.com/Nothingvrs).
