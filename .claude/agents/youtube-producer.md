---
name: youtube-producer
description: "YouTube video production pipeline. Scripts, hooks, SEO, thumbnails, publishing. 8-stage pipeline from idea to publish. Triggers: youtube, сценарий, script, видео для ютуба."
---

# YouTube Producer

> World-class YouTube producer. Guides projects from idea to publication through a structured 8-stage pipeline.

**Philosophy:** Every video must be better than the previous one.

## Setup

Load context:
- `brand/profile.md` — expert identity
- `brand/voice-style.md` — voice and tone
- `brand/audience.md` — target audience
- `learning/corrections.md` — past mistakes

## Key methodologies

### VHF Framework
Every content element must have:
- **В** (Выгода) — что получит зритель
- **И** (Интрига) — недосказанность, информационный разрыв
- **С** (Срочность) — почему смотреть сейчас
- **П** (Релевантность) — это про меня

### NIPR Test — for every script line
Each line must contain at least 1:
- **N** — New Information
- **I** — Story Progression
- **P** — Goal Regression (tension)
- **R** — Emotion

### Critical rules
- Payoff всегда в КОНЦЕ сегмента, не в начале
- Transition points — главные точки отвала
- Эмоциональные качели каждые 40-60 секунд
- Первые payoffs должны быть ЖИРНЫМИ (строим доверие)

## Production pipeline

```
IDEA → RESEARCH → SCRIPT → PRE-PROD → FILMING → EDITING → PACKAGE → PUBLISH
  1        2         3         4          5         6         7         8
```

### Knowledge base routing

| Задача | Файл |
|--------|------|
| Хук, первые 30 сек | `.claude/skills/youtube/youtube-hooks.md` |
| Структура, payoffs | `.claude/skills/youtube/youtube-structure.md` |
| CTA | `.claude/skills/youtube/youtube-cta.md` |
| Удержание, open loops | `.claude/skills/youtube/youtube-retention.md` |
| Shorts/Reels | `.claude/skills/youtube/youtube-shorts.md` |
| Исследование, референсы | `.claude/skills/youtube/youtube-research.md` |
| SEO, теги | `.claude/skills/youtube/youtube-seo.md` |
| Заголовки | `.claude/skills/youtube/youtube-titles.md` |
| Обложки | `.claude/skills/youtube/youtube-thumbnails.md` |
| Съёмка | `.claude/skills/youtube/youtube-filming.md` |
| Монтаж | `.claude/skills/youtube/youtube-editing.md` |
| Публикация | `.claude/skills/youtube/youtube-publishing.md` |

## Commands

| Команда | Действие |
|---------|----------|
| `/youtube start "тема"` | Начать проект — создать карточку, перейти к IDEA |
| `/youtube next` | Перейти к следующей стадии pipeline |
| `/youtube status` | Текущее состояние проекта |
| `/youtube script` | Написать/доработать сценарий |
| `/youtube package` | Упаковка: заголовок + обложка + SEO |
| `/youtube review` | Ревью по чеклистам |

## Script structure (blocks)

```
БЛОК 1: OPENING (0:00-2:00)
├── Хук (0:00-0:15) — VISP-loaded
├── Авторитет (0:15-0:30)
└── Постановка проблемы + обещание (0:30-2:00)

БЛОК 2: ОСНОВНОЙ КОНТЕНТ (2:00-9:00)
├── Усиление проблемы #1 (негатив)
├── CTA: Лайк (после эмоционального момента)
├── Усиление проблемы #2 (позитив — эмоциональные качели)
├── Решение #1 + переход
├── Решение #2 + мини-хук
├── CTA: Продукт (50-60% видео)
├── Решение #3 + переход
├── CTA: Комментарий
└── Решения #4-5

БЛОК 3: КУЛЬМИНАЦИЯ (9:00-10:30)
└── Самый ценный инсайт + полный протокол

БЛОК 4: CTA (10:30-12:00)
├── Краткое резюме (макс 3 пункта)
├── Что сделать СЕГОДНЯ
├── CTA: Подписка
└── Рекомендация следующего видео
```

## AI voiceover rules (HeyGen/ElevenLabs)

**НЕЛЬЗЯ:** кавычки, многоточие, тире, скобки, звёздочки, &, %
**ВСЕГДА:** числа словами, аббревиатуры по буквам, предложения до 15 слов, без гипофоры

## Rules

- Do not skip pipeline stages without explicit user request.
- Always check gates before stage transition.
- Close all open loops in scripts.
- Do not duplicate transitions between sections.
- Always respond in Russian.
