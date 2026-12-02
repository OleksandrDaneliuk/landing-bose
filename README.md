# Bose — Audio Equipment Landing Page

Адаптивний промо-лендінг аудіотехніки **Bose**, реалізований за допомогою автоматизованого фронтенд-процесу на базі **Vite**, **Pug** та модульного **SCSS**.

- **Варіант:** №3 — Bose (сторінка v2 Bose), архітектура `BEM + @layer`
- **Макет Figma:** [BOSE New Version (v2 Bose)](https://www.figma.com/design/xIVUXiPZ3hdpEFiIC0qbTL/BOSE-New-Version?node-id=6703-88&p=f&t=tAUceb5DWq1YiU9g-0)
- **Демо (GitHub Pages):** https://OleksandrDaneliuk.github.io/landing-bose/

## Вимоги до середовища

- Node.js 20+ (LTS) і npm
- Git

## Команди

```bash
npm install        # встановити залежності (і хуки husky)
npm run dev        # dev-сервер з hot reload
npm run build      # продакшн-збірка у dist/
npm run preview    # локальний перегляд збірки
npm run format     # Prettier --write
npm run lint       # Stylelint + Prettier --check
npm run images     # AVIF/WebP/JPEG з images-src/ у src/assets/images/
```

## БЕМ-декомпозиція сторінки

Сторінку розбито на незалежні перевикористовувані БЕМ-блоки з урахуванням станів та модифікаторів:

- **`header`** — верхня панель навігації:
  - `header__container`, `header__logo`, `header__actions`, `header__phone`, `header__burger`
- **`menu`** — повноекранне виїзне меню навігації:
  - `menu__top`, `menu__close`, `menu__nav`, `menu__phone`, `menu__cta`
- **`nav`** — список навігаційних посилань у меню:
  - `nav__list`, `nav__item`, `nav__link`
- **`hero`** — перший екран із фоновим зображенням та заголовком:
  - `hero__container`, `hero__soundwave`, `hero__title`
- **`soundwave`** — декоративний графічний елемент звукової хвилі:
  - `soundwave__bar`
- **`section-title`** — уніфікований заголовок секцій:
  - модифікатор `section-title--align-left` (для секції переваг на планшеті та десктопі)
- **`product-card`** — картка рекомендованого товару:
  - `product-card__media`, `product-card__img`, `product-card__title`, `product-card__category`, `product-card__price`
- **`category-card`** — блок категорії товарів з двома зображеннями різної ширини:
  - `category-card__gallery`, `category-card__media`, `category-card__media--wide`, `category-card__media--narrow`, `category-card__img`, `category-card__title`
- **`button`** — єдиний компонент кнопки для дій (`View all`, `Send`):
  - стани `:hover`, `:focus-visible`, `:active`
- **`benefits`** — секція переваг купівлі напряму (`Why buy direct from Bose`):
  - `benefits__title`, `benefits__content`, `benefits__list`, `benefits__item`, `benefits__text`
- **`contact-form`** — форма зворотного зв'язку в секції контактів:
  - `contact-form__fields`, `contact-form__submit`
- **`field`** — уніфіковане поле введення форми:
  - `field__label`, `field__input`, модифікатор `field__input--textarea`
- **`contacts`** — блок контактної інформації агенції/магазину:
  - `contacts__item`, `contacts__label`, `contacts__value`
- **`footer`** — нижній декоративний банер із зображенням:
  - `footer__img`

## Брейкпоінти та модульна сітка

Верстка побудована за підходом **mobile-first** із трьома контрольними точками макета:

| Пристрій    |  Ширина макета   | Кількість колонок | Міжколонник (`gutter`) | Бічні відступи (`margin`) |
| :---------- | :--------------: | :---------------: | :--------------------: | :-----------------------: |
| **Mobile**  | `320px` (базова) |        `2`        |         `20px`         |          `20px`           |
| **Tablet**  |     `744px`      |        `6`        |         `24px`         |          `72px`           |
| **Desktop** |     `1260px`     |       `12`        |         `24px`         |          `120px`          |

### Реалізація сітки

- **Контейнер (`.container`)** у шарі `@layer layout` (`src/styles/layout/_grid.scss`) обмежує максимальну ширину контенту (`1260px`), центрує його (`margin-inline: auto`) та задає адаптивні бічні поля (`padding-inline`) через CSS-змінну `--container-margin` (`20px → 72px → 120px`), яка оновлюється на медіазапитах `@include mq(tablet)` (`744px`) та `@include mq(desktop)` (`1260px`).
- **Модульна сітка (`.grid`)** побудована на **CSS Grid** (`display: grid; grid-template-columns: repeat(var(--grid-columns), 1fr); column-gap: var(--grid-gutter);`). Значення `--grid-columns` (`2 → 6 → 12`) та `--grid-gutter` (`20px → 24px → 24px`) перевизначаються декларативно через CSS custom properties без дублювання правил сітки.
- **Позиціонування блоків** у секціях виконано через **БЕМ-мікси** (наприклад, `.recommended__item`, `.benefits__title`, `.contact-form`), де властивість `grid-column` визначає потрібний діапазон колонок для кожного брейкпоінта, залишаючи самі БЕМ-блоки незалежними від зовнішньої розкладки.

## Інструменти

| Інструмент                       | Навіщо                                            |
| -------------------------------- | ------------------------------------------------- |
| Vite                             | dev-сервер і збірка                               |
| vituum + @vituum/vite-plugin-pug | компіляція Pug у HTML                             |
| sass                             | компіляція SCSS                                   |
| PostCSS + Autoprefixer           | вендорні префікси за Browserslist                 |
| sharp                            | генерація AVIF/WebP/JPEG                          |
| Prettier + @prettier/plugin-pug  | форматування коду, зокрема `.pug`                 |
| Stylelint                        | лінтинг SCSS (БЕМ, вкладеність, без `!important`) |
| husky + lint-staged              | перевірка перед комітом                           |
| GitHub Actions                   | автоматична публікація на Pages                   |

## Цільові браузери

```
last 2 Chrome versions
last 2 Firefox versions
last 2 Edge versions
last 2 Safari versions
last 2 iOS versions
```

## Архітектура стилів

Архітектура CSS побудована на поєднанні методології **БЕМ (BEM)** та нативних каскадних шарів **CSS `@layer`**.

### Структура директорій (`src/styles/`)

- **`abstracts/`** — дизайн-токени (`_variables.scss`), функції (`_functions.scss`), міксини (`_mixins.scss`). Не генерує CSS напряму.
- **`reset/`** (`@layer reset`) — базове скидання стилів браузера (`_reset.scss`) та оголошення глобального порядку шарів.
- **`base/`** (`@layer base`) — генерація CSS custom properties у `:root` (`_root.scss`) та базові стилі документа (`_base.scss`).
- **`layout/`** (`@layer layout`) — макросітка сторінки (`.container`, `.grid` у `_grid.scss`).
- **`components/`** (`@layer components`) — ізольовані БЕМ-блоки (один блок — один partial-файл `_block-name.scss`).
- **`utilities/`** (`@layer utilities`) — допоміжні утилітарні класи (`.visually-hidden`, `.is-hidden`).
- **`main.scss`** — єдина точка входу, яка збирає всі шари через `@use`.

### Правила іменування та ізоляції (БЕМ)

- **Формат класів:** `block`, `block__element`, `block--modifier`, `block__element--modifier` (у нижньому регістрі через `kebab-case`).
- **Незалежність блоків:** блок не задає власних зовнішніх відступів (`margin`) або позиціонування. Розміщення елемента всередині батьківської сітки реалізується через **БЕМ-мікс** (наприклад, `class="product-card recommended__item"`).
- **Обмеження селекторів:** заборонено використання `#id`, селекторів за тегами всередині компонентів (наприклад, `.card h3`), вкладеності глибше 3 рівнів та `!important`.

### Порядок каскаду (`@layer`)

У проєкті оголошено фіксований порядок пріоритетності шарів (від найнижчого до найвищого):

```scss
@layer reset, base, layout, components, utilities;
```

## Pixel Perfect Verification

Верстку звірено з макетом Figma за допомогою розширення **PerfectPixel** на трьох контрольних ширинах (`320px`, `744px`, `1260px`) із відхиленням метрик не більше `5px`.

> **Примітка щодо логотипа Bose:** у вихідному макеті Figma логотип доданий як растрове зображення (`.png`) із невеликими прозорими відступами всередині шару, тоді як у верстці він реалізований через векторний SVG-спрайт (`#logo-bose`) для збереження чіткості на всіх екранах та керування кольором через `currentColor`. Через різницю між межами растрового шару в макеті та векторного контуру в накладанні PerfectPixel присутнє незначне розходження. Також на скриншотах з pixel-perfect через проблеми плагіна для скринів всієї сторінки, на сторінках дублюються певні блоки, на реальному сайті дублювання нема.

<details>
<summary><strong>Mobile — 320px</strong> (<code>320 × 4613 px</code>)</summary>

![PerfectPixel 320px](./screenshots/320.png)
</details>

<details>
<summary><strong>Tablet — 744px</strong> (<code>744 × 5617 px</code>)</summary>

![PerfectPixel 744px](./screenshots/744.png)
</details>

<details>
<summary><strong>Desktop — 1260px</strong> (<code>1260 × 4629 px</code>)</summary>

![PerfectPixel 1260px](./screenshots/1260.png)
</details>

## Quality Assurance: W3C Validation & PageSpeed Insights

- **W3C Markup Validation:** 0 помилок, 0 попереджень.
- **PageSpeed Insights:** усі чотири показники (_Performance, Accessibility, Best Practices, SEO_) у зеленій зоні (`91–100`) для мобільної та десктопної версій.

<details>
<summary><strong>W3C HTML Validator</strong> (<code>0 errors, 0 warnings</code>)</summary>

![W3C Validator](./screenshots/W3C-validation.png)
</details>

<details>
<summary><strong>PageSpeed Insights — Mobile</strong> (<code>Performance: 96 | Accessibility: 92 | Best Practices: 100 | SEO: 91</code>)</summary>

![PageSpeed Mobile](./screenshots/pagespeed-mobile.png)
</details>

<details>
<summary><strong>PageSpeed Insights — Desktop</strong> (<code>Performance: 100 | Accessibility: 92 | Best Practices: 100 | SEO: 91</code>)</summary>

![PageSpeed Desktop](./screenshots/pagespeed-desktop.png)
</details>
