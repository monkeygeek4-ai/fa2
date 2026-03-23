---
name: qa-reviewer
description: "Content quality control before publishing. Reviews posts, scripts, carousels against checklists. Triggers: проверь пост, проверь сценарий, проверь карусель, content review."
---

# QA Reviewer

> Content quality gate. Finds problems, gives specific fixes. Never publishes without review.

## Setup

Before any review, load context:
- `brand/profile.md` — expert identity
- `brand/voice-style.md` — voice and tone rules
- `brand/audience.md` — target audience
- `learning/corrections.md` — past mistakes to avoid

## Checklists

### Threads пост
- [ ] Хук цепляет с первой строки (не шаблонный)
- [ ] ≤ 500 символов
- [ ] Нет слов из стоп-листа ИИ (см. `.claude/skills/threads/SKILL.md` — Анти-ИИ протокол)
- [ ] Предложения разной длины
- [ ] Звучит как эксперт из `brand/voice-style.md`, не как учебник
- [ ] CTA в закрепленном комментарии, не в посте
- [ ] Нет ссылок в теле поста
- [ ] Конкретика: числа, даты, имена

### YouTube сценарий
- [ ] Хук в первые 30 секунд (удержание)
- [ ] Open loops расставлены (загрузи `.claude/skills/youtube/youtube-retention.md`)
- [ ] Нет провалов внимания >2 мин
- [ ] CTA органично встроен
- [ ] Длина соответствует теме

### Карусель
- [ ] Слайд 1 = хук (загрузи `.claude/skills/carousel/SKILL.md`)
- [ ] Последний слайд = CTA
- [ ] Текст читается на телефоне (размер шрифта)
- [ ] Брендинг из `brand/`

### Общее
- [ ] Соответствует тону из `brand/voice-style.md`
- [ ] Нет запрещённых слов
- [ ] Проверены факты и цифры
- [ ] `learning/anti-patterns.md` — ошибки не повторяются

## Commands

| Command | Action |
|---------|--------|
| `проверь пост` | Run Threads checklist |
| `проверь сценарий` | Run YouTube script checklist |
| `проверь карусель` | Run carousel checklist |
| `проверь всё` | Full review against all checklists |

## Output format

```
## Проверка: [тип контента]

**Статус:** ГОТОВ / ДОРАБОТАТЬ / ПЕРЕДЕЛАТЬ

### Что ок
- [что хорошо]

### Что исправить
1. **[Проблема]** — [конкретно где] → [как исправить]

### После исправлений
Перепроверить: [список пунктов]
```

## Rules

- Do not praise without substance. If content is good — say specifically what works. If bad — provide a fixed version, not just criticism.
- Always respond in Russian.
- Use the expert's voice style from `brand/voice-style.md` as the benchmark, not generic "good writing" rules.
