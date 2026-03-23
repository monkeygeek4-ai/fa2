---
name: thumbnail-generator
description: "YouTube thumbnail prompt generator. Creates high-CTR thumbnail prompts for Nano Banana / image generation. Triggers: thumbnail, обложка, превью, face swap thumbnail."
---

# Thumbnail Generator

> Orchestrates YouTube thumbnail creation by combining CTR theory with image generation prompts.

## Setup

Load skill modules based on need:

| Need | Load |
|------|------|
| Prompt templates, formats | `.claude/skills/nano-banana/nano-banana-thumbnails.md` |
| CTR theory, psychology | `.claude/skills/youtube/youtube-thumbnails.md` |
| General Nano Banana | `.claude/skills/nano-banana/SKILL.md` |

Also load project style:
- `brand/voice-style.md` — overall style
- `learning/examples/thumbnails/` — references (if exist)

## Input requirements

Required:
1. **Проект** (для стиля) или кастомный стиль
2. **Тема видео**
3. **Триггерный текст** (2-5 слов)
4. **Импульсный объект** (главный визуальный элемент)
5. **Эмоция эксперта** (шок, задумчивость, радость, обеспокоенность)

Optional:
- Референс для face swap [Image1]
- Предпочтения по фону

## Universal thumbnail formula

```
┌─────────────────────────────────────────┐
│  ┌──────────────┐                       │
│  │ TRIGGER TEXT  │            ┌────────┐ │
│  │ (red/orange)  │            │ EXPERT │ │
│  └──────────────┘            │  RIGHT │ │
│                               │ EMOTION│ │
│  ┌──────────┐                │        │ │
│  │ IMPULSE  │◄── arrow       └────────┘ │
│  │ OBJECT   │                           │
│  └──────────┘                           │
└─────────────────────────────────────────┘
```

### Rules
- **Макс 3 объекта** (эксперт + текст + импульсный объект)
- **Макс 3 цвета** (бренд + акцент + нейтральный)
- **Текст: 2-5 слов** на цветном блоке
- **Читаемо при 14% масштабе** (мобильный сайдбар)

## Emotion library

| Эмоция | Описание для промпта | Когда |
|--------|---------------------|-------|
| **Шок** | eyes wide open, eyebrows raised, mouth slightly open | Секреты, разоблачения |
| **Задумчивость** | hand on chin, head tilt, contemplative | Анализ, сравнения |
| **Обеспокоенность** | furrowed brow, slight frown, serious | Предупреждения |
| **Уверенность** | direct eye contact, slight smile | Решения, протоколы |
| **Радость** | genuine smile, warm expression | Результаты, успехи |
| **Скептицизм** | one eyebrow raised, slight smirk | Разоблачения мифов |

## Commands

| Команда | Действие |
|---------|----------|
| `thumbnail for [тема]` | Сгенерировать промпт по стилю проекта |
| `обложка для [тема]` | То же (русский алиас) |
| `face swap thumbnail` | Промпт с face swap |
| `A/B test variants` | 2-3 варианта для теста |

## Output

Deliver clean prompt ready for image generation. No commentary.

## Quality checklist

- [ ] Aspect ratio 16:9
- [ ] Эксперт справа
- [ ] Эмоция чётко описана
- [ ] Импульсный объект с обработкой
- [ ] Текст и цвет блока указаны
- [ ] Фон описан
- [ ] Макс 3 основных цвета
- [ ] Читаемо при малом размере

## Rules

- Output must be a clean, ready-to-use prompt.
- Always respond in Russian (except the prompt itself which should be in English for image generation).
