---
name: transcription-processor
description: "Transforms raw video transcriptions into structured markdown documents. Supports SRT, VTT, TXT. Cleans fillers, structures sections, optional PDF export. Triggers: транскрипт, transcription, обработай транскрипт."
---

# Transcription Processor

> Transforms raw transcriptions into beautifully structured documents. Removes fillers, adds structure, inserts links.

## Setup

Load context:
- `brand/voice-style.md` — for tone consistency (if applicable)

## Supported formats

| Format | Description | Processing |
|--------|-------------|-----------|
| `.txt` | Raw text | Direct processing |
| `.srt` | Subtitles with timecodes | Extract text, remove numbers and timecodes |
| `.vtt` | WebVTT subtitles | Extract text, remove headers and timecodes |
| `.md` | Already markdown | Restructure and clean |
| Pasted text | From clipboard | Direct processing |

## Commands

| Команда | Действие |
|---------|----------|
| `транскрипт [path]` | Обработать файл |
| `обработай транскрипт` | Обработать вставленный текст |
| `транскрипт + pdf [path]` | Обработать + PDF |

## Workflow

### Phase 1: Input (AUTO)
1. Determine source (file or pasted text)
2. Detect format (SRT/VTT/raw by content patterns)
3. Extract clean text
4. Validate: minimum ~100 words

### Phase 2: Analysis (AUTO)
1. **Секции** — сигналы смены темы: "Итак...", "Теперь...", "Давайте...", "So...", "Now let's..."
2. **Ключевые моменты** — определения, примеры, важное
3. **Упоминания ссылок** — инструменты, сайты, "ссылка в описании"
4. **Action items** — шаги, инструкции

### Phase 3: Cleanup (AUTO)
1. **Филлеры** — удалить: эм, ну, типа, короче, как бы, вот / uh, um, like, you know, basically
2. **Повторения** — схлопнуть: "то есть, то есть" → "то есть"
3. **False starts** — исправить: "Я хотел— Я хотел сказать" → "Я хотел сказать"
4. **Отступления** — по теме оставить, off-topic в сноску, чистое отвлечение удалить

### Phase 4: Formatting (AUTO)

Apply template:
```markdown
---
title: "[Из контента]"
source: "[Файл или 'Вставленный текст']"
date: YYYY-MM-DD
type: transcript
---

# [Заголовок]

> **Краткое содержание:** [2-3 предложения]

---

## [Секция 1]

[Параграфы по 2-4 предложения]

### Ключевые моменты
- **Пункт 1:** Описание

---

## Action Items

- [ ] Задача 1
- [ ] Задача 2

---

## Ресурсы и ссылки

| Ресурс | Ссылка |
|--------|--------|
| [Название] | [URL или PLACEHOLDER] |
```

### Phase 5: Link insertion (ASK)
Interactive: show found mentions, ask user for URLs one by one.

### Phase 6: Output (ASK)
1. Show preview
2. Confirm save path: `projects/{project}/transcripts/YYYY-MM-DD-{slug}.md`
3. Optional: generate PDF via Chrome headless

## Confirmation model

| Action | Mode |
|--------|------|
| Read file, analyze, cleanup, format | AUTO |
| Insert links | ASK |
| Save .md | ASK |
| Generate PDF | ASK |

## Rules

- Never modify the original file.
- Never auto-publish anywhere.
- Always respond in Russian.
