# Qadam — дизайн-скилл для Claude (мобильные экраны)

Скилл для Claude, который собирает **мобильные экраны** SAT-платформы **Qadam** в Figma
по правилам её дизайн-системы. Сделан по гайду «Свой дизайн-скилл для Claude», шаги 1–11.

- Figma-файл: **SAT preparation** (страница Design System — система, страница Design — экраны).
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

## Структура

```
qadam-plugins/
├── .claude-plugin/marketplace.json
├── plugins/qadam/
│   ├── .claude-plugin/plugin.json
│   └── skills/qadam-design-system/
│       ├── SKILL.md
│       └── references/ (keys.md, tokens.md, icons.md, changelog.md)
├── docs/ (TESTING.md, reviews/)
└── README.md
```

## Установка

    /plugin marketplace add <github-ник>/qadam-plugins
    /plugin install qadam@qadam-plugins

После установки перезапустите Claude Code. Нужно также подключение Claude к Figma (шаг 4 гайда).

## Обновление

Правка в `SKILL.md` или `references` → поднять версию в `plugin.json` и в начале description →
запись в `references/changelog.md` → коммит и пуш. Текущая версия: **1.3.4**.
