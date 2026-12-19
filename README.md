# goit-markup-hw-05

Домашнє завдання 5 курсу «HTML and CSS Fundamentals»: блокова модель і Flexbox:
геометрія, відступи і розташування блоків сторінки Web Studio за макетом Figma
«Web Studio (Version 5.1)», сторінка Homework #2-3.

- Жива сторінка: https://adomashova.github.io/goit-markup-hw-05/

## Що зроблено

- Модальне вікно з формою заявки (`modal.css`), розмітка після футера
- Бекдроп фіксований на весь в'юпорт, прихований за замовчуванням; клас
  `is-open` на `.backdrop` показує бекдроп і модалку
- Модалка по центру бекдропа, кнопка закриття у верхньому правому куті
- Поля Name, Phone, Email з іконками, Comment (`textarea` без зміни розміру),
  кастомний чекбокс з галочкою зі спрайту (показ через `opacity`)
- При фокусі рамка й іконка інпуту змінюють колір
- У футері форма підписки з полем E-mail і кнопкою Subscribe
- Нові іконки (close, person, phone, email, send, check) додані у спрайт
  `icons.svg`
- Переходи 250ms `cubic-bezier(0.4, 0, 0.2, 1)`

Щоб перевірити модалку, додай клас `is-open` до `<div class="backdrop">` у
DevTools.

## Структура

```
goit-markup-hw-05/
├── css/
│   ├── common.css
│   ├── features.css
│   ├── footer.css
│   ├── header.css
│   ├── hero.css
│   ├── main.css
│   ├── portfolio.css
│   └── team.css
├── images/
│   ├── hero-bg.jpg
│   ├── icons.svg
│   ├── portfolio-1.jpg … portfolio-6.jpg
│   └── team-1.jpg … team-4.jpg
├── .gitignore
├── .prettierrc
├── index.html
└── README.md
```
