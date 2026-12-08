# snippets-and-fonts-for-obsidian

CSS-сниппеты Obsidian и настройка шрифтов

## Что делает каждый сниппет

Файлы из `snippets/` копируются в `.obsidian/snippets/` и включаются через **Настройки → Оформление → CSS-сниппеты**. Для `06-bases.css` и `10-mobile.css` таблица описывает обновлённые версии, которые были выпущены отдельно после сборки ZIP.

| Сниппет | Что делает |
| --- | --- |
| `01-interface.css` | Раскрашивает папки с префиксами `00–08` и `99`, добавляет иконки ссылкам на файлы, центрирует H1, скругляет изображения и callouts. Скрывает свойства и кнопку добавления свойства в режиме чтения. Классы `show_properties` и `show_add_property_btn` возвращают их. Также содержит рейтинг `progress.star7` и класс `.my-center-btn` для центрирования кнопок. |
| `02-anuppuccin-colorschemes.css` | Дополнительные светлые и тёмные палитры для AnuPpuccin. Среди них Nord, Dracula, Gruvbox, Everforest, Rosé Pine и AMOLED. Выбор через Style Settings. |
| `03-journals.css` | Оформляет дневные и недельные заметки. Задаёт цвета по дням недели, стили заголовков, диапазон недели и панель навигации по датам. Подсвечивает сегодня и текущую неделю. |
| `04-dashboard.css` | Оформляет заметки с классом `dashboard`. Делает страницу широкой, превращает списки в сетку и добавляет светящиеся иконки с эффектом наведения. |
| `05-callouts.css` | Стили для `technic`, `home`, `clothes`, `dishes`, математических блоков вроде `theorem`, `proof`, `solution` и цитат `quote-card`. Также содержит раскладки `flexcontainer`, `flexcolumn` и `center`. |
| `06-bases.css` | Убирает фон и штатные тени нативных карточек Bases, добавляет горизонтальную прокрутку длинных свойств, поддерживает двухстрочный перенос `.bases-wrap-two` и скрывает `formula.wrap_space`. Для встраиваний с `hover-toolbar` скрывает панель до наведения или фокуса. Стили `Books`, `Games` и других именных видов закомментированы. |
| `07-tasks.css` | Оформляет кастомные статусы чекбоксов в стилях Border и AnuPpuccin. Превращает статусы `[0]–[9]` в цветные пузыри и скрывает поле `project::` в результатах Tasks. По классу `task-keep-continuations` не перечеркивать текст у выполненного чекбоксы, которые ставится под основной строкой чекбоксы через shift+enter.|
| `08-note-themes.css` | Оформляет отдельные заметки через `cssclasses`. Есть Minecraft (`minecraft`), RuneScape (`osrs`), бумажные фоны `page-white`, `page-manila`, `page-blueprint`, сетка `page-grid`, цвета чернил `pen-*` и перекраска изображений через `recolor-images`. |
| `09-code-effects.css` | Эффекты для кода, включаемые классами заметки. `code-amber` даёт янтарный цвет, `code-glow` — свечение, `read-code-screen` — экранные полосы, `read-code-crt` — эффект CRT с мерцанием. |
| `10-mobile.css` | Фикс LearnKit на телефоне. Панель `Again / Hard / Good / Easy` располагается под текстом карточки. Подключение и применение JetBrains Mono закомментированы. |
| `11-apple-mobile.css` | Оформление мобильного Obsidian в стиле Apple Notes. Меняет фон, жёлтые акценты, панели, разделители, цвета чекбоксов и размер текста. |

## Шаблоны шрифтов

Скопируй нужный CSS-блок в файл с расширением `.css` внутри `.obsidian/snippets/`, подставь название шрифта и включи сниппет в **Настройки → Оформление → CSS-сниппеты**.

Для системного шрифта используй его название. Если шрифт подключён через Font Menu, возьми имя из настроек плагина.

### 1. Заголовки другим шрифтом (во всех заметках)

```css
body {
  --h1-font: "My Font";
  --h2-font: "My Font";
  --h3-font: "My Font";
}
```

### 2. Заголовки другим шрифтом только в заметках с классом

Добавь в свойства заметки `cssclasses: fancy-headings`.

```css
.fancy-headings {
  --h1-font: "My Font";
  --h2-font: "My Font";
}
```

### 3. Вся заметка другим шрифтом + свой размер и интервал

Добавь в свойства заметки `cssclasses: reading-note`.

```css
.reading-note {
  --font-text: "My Font", serif;
  --font-text-size: 18px;
  --line-height-normal: 1.7;
}
```

### 4. Произвольный кусок текста

Вставь в заметку `<span class="hand">текст</span>`.

```css
.hand {
  font-family: "My Font", cursive;
  font-size: 1.15em;
}
```

### 5. Цитаты

```css
.markdown-rendered blockquote,
.cm-s-obsidian .HyperMD-quote {
  font-family: "My Font", serif;
  font-style: italic;
}
```

### 6. Таблицы

```css
.markdown-rendered table,
.cm-s-obsidian .cm-table-widget {
  font-family: "My Font", sans-serif;
}
```

### 7. Код (строчный и блоки)

```css
body {
  --font-monospace: "My Mono Font", monospace;
}
```

### 8. Жирный и курсив

```css
.markdown-rendered strong, .cm-s-obsidian .cm-strong { font-family: "My Font"; }
.markdown-rendered em,     .cm-s-obsidian .cm-em     { font-family: "My Font"; }
```

### 9. Свой callout с другим шрифтом

Вставь в заметку этот callout.

```markdown
> [!letter] Заголовок
> Текст
```

```css
.callout[data-callout="letter"] {
  --callout-icon: lucide-mail;
  font-family: "My Font", serif;
}
```

### 10. Шрифт только при экспорте в PDF / печати

```css
@media print {
  .markdown-preview-view {
    --font-text: "My Font", serif;
  }
}
```

### 11. Подключение шрифта вручную, без плагина

Замени заглушку в `src` на содержимое файла WOFF2 в Base64. Этот способ позволяет подключить шрифт без Font Menu.

```css
@font-face {
  font-family: "My Font";
  src: url(data:font/woff2;base64,СЮДА_ВСТАВИТЬ_ДЛИННУЮ_СТРОКУ) format("woff2");
  font-weight: 400;
  font-style: normal;
}
```

## Архивные сниппеты

Эти исходники сохранены для справки и лежат в `archive/`.

### `fix-ink-wrap.css`

Правка позиционирования рукописных вставок Ink в режиме чтения. Активный блок задаёт `position: relative`.

```css
/* Исправление reading view у handwritten-ink code block'а через position: absolute у блоков Ink в Reading View */

.markdown-reading-view .handwritten-ink,
.markdown-reading-view .handwritten-ink pre,
.markdown-reading-view .handwritten-ink code,
.markdown-reading-view [class*="handwritten-ink"] {
    position: relative !important;
/*    top: auto !important;
    left: auto !important;
    right: auto !important;
    bottom: auto !important;
    float: none !important;
    clear: both !important;
    display: block !important;
    width: 100% !important;
    max-width: 100% !important;
    margin: 0 !important;
    box-sizing: border-box !important;*/
}

/* Дополнительно — сброс для родительских контейнеров 
.markdown-reading-view .markdown-preview-view {
    position: static !important;
}

Горизонтальная прокрутка (оставляем, но без absolute) 
.markdown-reading-view .handwritten-ink pre {
    overflow-x: auto !important;
}*/
```

### `gcal-tweaks.css`

Скрывает миниблок с датой рядом с событием и убирает нижний разделитель дня.

```css
/*прячет миниблок с датой и днем рядом с событием*/
.gcal-schedule-date-display {
  visibility: hidden;
}
.gcal-schedule-day-container {
  border-bottom: none !important;
}
```

### `slipbox.css`

Стили линованных карточек представления Deck. В исходнике пропущены двоеточия в декларациях и есть ошибки в селекторах. Перед включением его понадобится исправить.

```css
/*source: https://www.reddit.com/r/ObsidianMD/comments/1wlal3y/who_else_cant_get_over_the_nostalgia_for_real/ */
.view-content.slipbox-deck-view {
  --slipbox-deck-card-width 800px;
  --slipbox-viewed-card-width 800px;
  --slipbox-viewed-card-max-height none;
  --slipbox-card-aspect-ratio calc(8  5);
}

 Covers Deck and floating Viewedediting cards. Desk keeps compact styling. 
.view-content.slipbox-deck-view .slipbox-card {
  --slipbox-card-radius 4px;
  --slipbox-card-paper-color #fafafa;
  --slipbox-card-chrome-color #fafafa;
  --slipbox-card-text-color #202124;
  --slipbox-card-padding-x 16px;
  --slipbox-card-padding-y 0px;
  --slipbox-card-font-size 13px;
  --slipbox-card-line-height 24px;
  --slipbox-card-paper-image repeating-linear-gradient(
    to bottom,
    transparent 0 23px,
    #72aaff 23px 24px
  );

   Keep the pale paper readable in either Obsidian theme. 
  --text-normal #202124;
  --text-muted #59616d;
  --text-faint #9399a2;
  --text-accent #145ac4;
  --link-color #145ac4;
  --link-color-hover #0c4093;
  --bold-color currentColor;
  --italic-color currentColor;
  color-scheme light;
}

 Address and title share the bold, left-aligned heading. Actions stay usable. 
.view-content.slipbox-deck-view .slipbox-card-address-row {
  grid-template-columns minmax(0, 1fr) auto;
  min-height 56px;
  padding 12px 16px;
  border-bottom-color #72aaff;
}

.view-content.slipbox-deck-view .slipbox-card-header-identity {
  grid-column 1;
  grid-template-columns auto minmax(0, 1fr);
  gap 6px;
}

.view-content.slipbox-deck-view .slipbox-card-actions {
  grid-column 2;
}

.view-content.slipbox-deck-view is(.slipbox-card-address, .slipbox-card-header-title) {
  color #202124;
  font-family var(--font-text);
  font-size 18px;
  font-weight 700;
  line-height 24px;
  letter-spacing normal;
  text-align left;
}

 Whole-line spacing keeps ordinary paragraphs, lists and small headings on
   the ruling. Images, equations, callouts and tables do not snap to a grid.
   Leave editing-container padding alone the textarea owns its padding. 
.view-content.slipbox-deck-view .slipbox-card-scroll.markdown-rendered {
  --p-spacing 24px;
  --heading-spacing 24px;
  --list-spacing 0px;
}

.view-content.slipbox-deck-view .slipbox-card-scroll.markdown-rendered is(p, ul, ol) {
  margin-block 0 24px;
}

.view-content.slipbox-deck-view .slipbox-card-scroll.markdown-rendered li  is(p, ul, ol) {
  margin-block 0;
}

.view-content.slipbox-deck-view .slipbox-card-scroll.markdown-rendered li {
  margin-block 0;
}

.view-content.slipbox-deck-view .slipbox-card-scroll.markdown-rendered is(h1, h2, h3, h4, h5, h6) {
  margin-block 24px;
  color #202124;
  font-size 13px;
  font-weight 700;
  line-height 24px;
}

 Obsidian renders footnotes inside the body; preserve the same line spacing. 
.view-content.slipbox-deck-view .slipbox-card-scroll.markdown-rendered .footnotes {
  margin-top 24px;
  border-top 0;
  font-size 11px;
  line-height 24px;
}
```
