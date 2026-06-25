# goit-markup-hw-03

Навчальний проєкт у межах курсу **GoIT** — Модуль 3 «Блокова модель. Flexbox».
Продовження верстки лендингу **WebStudio**: до базової стилізації з ДЗ-2 додано
**розкладку** — геометрію (ширина, відступи, поля, рамки) та позиціювання
контенту за допомогою **Flexbox** точно за макетом.

**Демо:** https://marynashavlak.github.io/goit-markup-hw-03/

## Опис

Сторінку зверстано за макетом із дотриманням семантики HTML та оформлено за
допомогою CSS. Складається з таких блоків:

- **Header** — логотип `WebStudio`, навігація (`Features`, `Team`, `Portfolio`)
  та контакти, вирівняні в один ряд через Flexbox; висота формується
  вертикальними паддінгами посилань, знизу — тонка рамка
- **Hero** — заголовок «Effective Solutions for Your Business» і кнопка
  `Order Service` на темному тлі
- **Features** — чотири переваги компанії в один ряд (заголовок секції
  прихований патерном `sr-only`)
- **Our Team** — чотири картки членів команди з фото та посадами
- **Our Portfolio** — шість проєктів-карток, розкладених сіткою з переносом
  рядків
- **Footer** — логотип `WebStudio` і короткий опис компанії

## Технології

- HTML5 (семантична розмітка)
- CSS3 — **Flexbox**, блокова модель, геометрія та позиціювання, стани `:hover`
  / `:focus`
- [modern-normalize](https://github.com/sindresorhus/modern-normalize) —
  нормалізація стилів
- [Google Fonts](https://fonts.google.com/) — `Roboto` та `Raleway`
- [Prettier](https://prettier.io/) — форматування коду

## Розкладка

- Спільний клас `.container` (`max-width: 1158px`, центрований, бокові паддінги
  по `15px`) обгортає контент хедера, футера й секцій
- Усі секції мають однакові вертикальні відступи через клас `.section`
  (`padding: 120px 0`)
- Ширина елементів списків задана через `calc()` відповідно до кількості колонок
  і проміжків між ними
- Висота елементів не фіксується — її визначає контент

## Організація стилів

У `index.html` підключається лише `css/main.css`, який імпортує решту файлів у
визначеному порядку:

```
@import './common.css';
@import './header.css';
@import './hero.css';
@import './features.css';
@import './team.css';
@import './portfolio.css';
@import './footer.css';
```

Глобальні та базові стилі (скидання відступів, `.container`, `.section`,
`.sr-only`, логотип, заголовок секції) описані в `common.css`, стилі конкретних
блоків — у відповідних файлах.

## Структура

```
goit-markup-hw-03/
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
│   ├── portfolio-1.jpg … portfolio-6.jpg
│   └── team-1.jpg … team-4.jpg
├── .gitignore
├── .prettierrc
├── index.html
└── README.md
```
