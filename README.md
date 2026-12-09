# Qadam — дизайн-скилл и скилл брейншторма для Claude

Скилл для Claude, который собирает **мобильные экраны** SAT-платформы **Qadam** в Figma
по правилам её дизайн-системы. Сделан по гайду «Свой дизайн-скилл для Claude», шаги 1–11.

- Figma-файл: **SAT preparation (Copy)** — https://www.figma.com/design/bBLsPYQ6Uo7IGUbWL72BNW (библиотека опубликована).
- Схема FigJam (урок 2): https://www.figma.com/board/M765j88SOv0kLKFiEu2Uef
- Скилл: [`plugins/qadam/skills/qadam-design-system/SKILL.md`](plugins/qadam/skills/qadam-design-system/SKILL.md)
- Тестирование: [`docs/TESTING.md`](docs/TESTING.md)

## Что сделано

**Дизайн-система в Figma (шаги 1–4)**
- Инвентаризация 54 экранов: все компоненты и стили реально используются на экранах.
- Два уровня цветовых переменных: `Primitives` (палитра, скрыта) и `Theme` — 59 ролей
  (`text/*`, `surface/*`, `accent/*`, `border/*`, `icon/*` …) со Scopes и описаниями.
- Текстовые стили по ролям: `Heading/H1–H3`, `Body/M`, `Body/S`, `Label/M`, `Caption`, `Display`
  и мобильные `Mobile/*`. Переменные `Spacing`, `Radius`, `Size` (в т.ч. мобильная сетка 390 × 844).
- Мобильные компоненты: `App bar (mobile)` и `Tab bar (mobile)`.
- Неиспользуемые компоненты вынесены в Archive, страница оформлена: Cover, Read me, секции.

**Скилл (шаги 5–8)**
- `references/keys.md` — каталог компонентов (id, ключи, варианты, текстовые слои).
- `references/tokens.md` — переменные и стили с id.
- `references/icons.md` — иконки.
- `SKILL.md` — железные правила, анатомия мобильного экрана, каталог «что когда брать»,
  рецепты экранов, порядок работы, самопроверка.

**Проверка (шаг 7)** — 7 раундов на изолированных агентах (21 экран) + живая сборка в Figma.
Подробно — [`docs/TESTING.md`](docs/TESTING.md).

**Урок 2 «От идеи до макета» (v1.4.0)**
- Второй скилл [`qadam-product-brainstorm`](plugins/qadam/skills/qadam-product-brainstorm/SKILL.md): вопросы по одному,
  5+ решений, бриф по шаблону, блок-схема экранов в FigJam по `flow-rules.md`.
- Бриф фичи: [`features/sat-practice/brief.md`](features/sat-practice/brief.md) — экраны A1–C2, сценарии, открытые вопросы.
- Блок-схема в FigJam: 3 дорожки (A · Start practice, B · Answer questions, C · Results), ромб «Answer correct?».
- Страница Figma **Practice flow**: секция «Practice — flows» — дорожки сверху вниз, подписи «код · название» и «When:»,
  заметки (Alert), 9 стрелок — клоны коннектора из FigJam, привязанные к экранам.
- В скилл дизайна добавлен раздел «Laying out screens: section, lanes, arrows» и `references/arrows.md`.
- Файл Figma перестроен по шагу 3.1 урока 1: Cover, Read me, Foundations, страница на группу компонентов, Product, Archive.

## Структура

```
qadam-plugins/
├── .claude-plugin/marketplace.json
├── plugins/qadam/
│   ├── .claude-plugin/plugin.json
│   └── skills/
│       ├── qadam-design-system/
│       │   ├── SKILL.md
│       │   └── references/ (keys.md, tokens.md, icons.md, arrows.md, changelog.md)
│       └── qadam-product-brainstorm/
│           ├── SKILL.md
│           └── references/ (brief-template.md, flow-rules.md)
├── features/sat-practice/brief.md
├── docs/ (TESTING.md, reviews/)
└── README.md
```

## Установка

    /plugin marketplace add Drollstump/qadam
    /plugin install qadam@qadam-plugins

После установки перезапустите Claude Code. Нужно также подключение Claude к Figma (шаг 4 гайда).

## Обновление

Правка в `SKILL.md` или `references` → поднять версию в `plugin.json` и в начале description →
запись в `references/changelog.md` → коммит и пуш. Текущая версия: **1.4.0**.

    /plugin marketplace update qadam-plugins
    /plugin update qadam@qadam-plugins
