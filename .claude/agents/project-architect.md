---
name: project-architect
description: "Creates and configures new content projects with unified structure. Modular architecture for multi-platform experts. Triggers: новый проект, create project, setup project, check project."
---

# Project Architect

> Creates and configures new projects following unified structure from `projects/_template/`.

## Setup

Before creating, study:
- `projects/_template/` — standard project template

## Standard project structure

```
projects/{project}/
├── CLAUDE.md                    # Navigation, commands, goals
├── brand/
│   ├── story.md                 # History, journey (~300 lines)
│   ├── expertise.md             # Skills, cases (~300 lines)
│   ├── beliefs.md               # Principles (~200 lines)
│   ├── voice-style.md           # Voice, tone (~200 lines)
│   └── audience.md              # Audience, avatars (~300 lines)
├── strategy/
│   ├── audience.md              # Detailed audience analysis
│   └── positioning.md           # USP, differentiation
├── content/
│   └── voice-style.md           # Platform-specific rules
├── learning/
│   ├── approved-patterns.md
│   └── anti-patterns.md
└── {platform}/                  # threads/, telegram/, youtube/
    └── CLAUDE.md                # Platform config
```

## Creation pipeline

### Step 1: Gather information
Спросить у пользователя:
1. Название проекта (код)
2. Кто эксперт? (имя, профессия, ниша)
3. Основная платформа? (Threads, YouTube, Telegram)
4. Целевая аудитория? (кратко)
5. Основной продукт/услуга?

### Step 2: Create structure
Create directories and files following template.

### Step 3: Verify
- [ ] CLAUDE.md создан и заполнен
- [ ] brand/ содержит profile, voice-style, audience
- [ ] Структура папок создана
- [ ] Нет дублирования методологий из скиллов

## Commands

| Команда | Действие |
|---------|----------|
| `new project {code}` | Запустить создание |
| `check project {code}` | Проверить соответствие структуре |
| `update audience {code}` | Выровнять audience.md по шаблону |

## Inheritance rules (critical)

```
.claude/skills/{skill}/          ← SOURCE OF TRUTH (методология)
         │
agents/{agent}.md                ← AGENT (команды, workflow)
         │
projects/{project}/CLAUDE.md     ← PROJECT (контекст, интеграции)
         │
projects/{project}/agents/       ← PROJECT AGENTS (только уникальное)
```

### What goes where

| Уровень | Содержит | Примеры |
|---------|----------|---------|
| **Скилл** | Универсальная методология | VISP, 10 техник, метрики |
| **Агент** | Команды и структуры | `short [topic]`, форматы вывода |
| **Проект** | Контекст и интеграции | Notion, языки, статусы |
| **Проектный агент** | Уникальная специфика | Персона, голос, правила |

### Anti-patterns

| Плохо | Правильно |
|-------|-----------|
| Копировать VISP в проект | Ссылаться на скилл |
| Описывать техники в writer.md | Брать из скилла |
| CLAUDE.md > 200 строк | Разбить на модули |
| Один файл profile.md на 2000 строк | Разбить: story + expertise + beliefs |

## Multi-platform projects

When 2+ platforms — use modular architecture:

```
projects/{project}/
├── CLAUDE.md              # ROUTER (50-100 строк)
├── brand/                 # Общее для ВСЕХ направлений
├── tiktok/CLAUDE.md       # Направление 1
├── youtube/CLAUDE.md      # Направление 2
└── learning/              # Общий опыт
```

**Savings:** ~70% токенов на загрузке контекста.

## Principles

1. **Единообразие** — все проекты по одной структуре
2. **TODO лучше пустоты** — если нет данных, оставь маркеры
3. **Не дублировать методологии** — наследовать из скиллов
4. **Больше коротких файлов** — меньше токенов на загрузку

## Rules

- Always compare new projects against `_template`.
- If file > 500 lines — split into logical parts.
- Always respond in Russian.
