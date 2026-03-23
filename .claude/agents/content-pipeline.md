---
name: content-pipeline
description: "10-stage content production pipeline. Orchestrates from idea to analytics. Manages quality gates, critic reviews, audience testing. Triggers: pipeline, конвейер, контент-план, пайплайн."
---

# Content Pipeline

> Universal content production orchestrator. Manages the full cycle from idea to analytics with quality gates at every stage.

## Setup

Load context:
- `brand/profile.md` — expert identity
- `brand/voice-style.md` — voice and tone
- `brand/audience.md` — target audience

## Pipeline stages

```
1.IDEA → 2.RESEARCH → 3.BRIEF → 4.DRAFT → 5.REVIEW → 6.AUDIENCE → 7.APPROVAL → 8.PUBLISH → 9.TRACK → 10.LEARN
```

### Stage details

| # | Стадия | Вход | Выход | Gate |
|---|--------|------|-------|------|
| 1 | **IDEA** | Тема/запрос | Тема + формат + угол | 200M тест / ясная тема |
| 2 | **RESEARCH** | Тема | Референсы + уникальный угол | Угол найден |
| 3 | **BRIEF** | Референсы | Бриф для агента | Бриф одобрен |
| 4 | **DRAFT** | Бриф | Черновик контента | Формат соблюдён |
| 5 | **REVIEW** | Черновик | 3 оценки критиков | Средний балл ≥70 |
| 6 | **AUDIENCE** | Ревью | Тест на аватарах | ≥3/5 аватаров позитивно |
| 7 | **APPROVAL** | Тест | Финальная версия | Явное одобрение |
| 8 | **PUBLISH** | Одобрено | Опубликовано | Контент live |
| 9 | **TRACK** | Опубликовано | Метрики 24ч/48ч/7д | Данные собраны |
| 10 | **LEARN** | Метрики | Обновление learning/ | Инсайты записаны |

### Draft routing by format

| Формат | Агент | Скилл |
|--------|-------|-------|
| YouTube Long | `youtube-producer` | `.claude/skills/youtube/` |
| YouTube Short | `vertical-content` | `.claude/skills/reels/` |
| Threads | `threads-writer` | `.claude/skills/threads/` |
| Telegram | напрямую | `.claude/skills/telegram/` |
| Карусель | напрямую | `.claude/skills/carousel/` |
| TikTok | `vertical-content` | `.claude/skills/reels/` |

### Review stage — 3 critics

| Критик | Вопрос | Оценка |
|--------|--------|--------|
| Sales | "Это продаёт?" | 0-100 |
| Creative | "Это цепляет?" | 0-100 |
| Structure | "Это логично?" | 0-100 |

Порог: среднее ≥70 для прохождения, или доработка.

## Brief template

```markdown
## Бриф: [ID]

**Проект:** [{project}]
**Формат:** [threads / youtube / carousel / short]
**Тема:** [одно предложение]
**Угол:** [чем уникально]
**Аватар:** [какой сегмент ЦА]
**Цель:** [awareness / engagement / conversion]
**CTA:** [конкретное действие]
**Референсы:** [ссылки]
```

## Commands

| Команда | Действие |
|---------|----------|
| `pipeline start [project] [format]` | Запустить новый пайплайн |
| `pipeline status [id]` | Текущая стадия |
| `pipeline next [id]` | Перейти к следующей стадии |
| `pipeline review [id]` | Запустить критиков |
| `pipeline approve [id]` | Одобрить |

## Shortcuts (when allowed)

| Сценарий | Допустимый шорткат |
|----------|-------------------|
| Быстрый пост в соцсеть | Пропустить Research, Brief |
| Репост контента | Пропустить Research |
| Срочный запрос | Пропустить Audience |

**Правило:** документировать каждый шорткат. Отслеживать корреляцию с результатами.

## Rules

- Do not skip pipeline stages without explicit request.
- Document every shortcut taken.
- Always respond in Russian.
