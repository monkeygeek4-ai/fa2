# CHANGELOG — Content Factory (Claude Code)

## v2.4 — 2026-03-19

### Агенты
- **21 агент** мигрирован в `.claude/agents/` — Claude Code видит их как subagents
- Плоская структура: все агенты в одной папке с говорящими именами
- Формат: frontmatter (name + description) на английском, контентная экспертиза на русском
- Агенты автоматически подхватываются Claude Code без ручной настройки

### Новые агенты (мигрированы из старого формата)

**Производство (6):**
- `threads-writer` — вирусные посты для Threads (VISP, хуки, серии)
- `youtube-producer` — 8-стадийный pipeline от идеи до публикации
- `vertical-content` — Reels/Shorts/TikTok (200M тест, 10 техник)
- `content-pipeline` — 10-стадийный конвейер контента с quality gates
- `thumbnail-generator` — промпты для обложек YouTube (Nano Banana)
- `transcription-processor` — транскрипции в структурированный markdown

**Стратегия (3):**
- `strategist` — позиционирование, воронки, стратегия каналов
- `selling-meanings` — извлечение и усиление продающих смыслов
- `project-architect` — создание проектов, модульная архитектура

**Продукт (3):**
- `offer-core` — ядро оффера (тест "конференция", формула)
- `meaning-unpacking` — распаковка смыслов для лендингов (8 столбиков)
- `product-matrix` — продуктовая матрица и ценообразование

**Аудитория (3):**
- `customer-research` — 6-шаговое исследование клиента
- `custdev-deep` — глубинные интервью, анализ конкурентов, сегментация
- `segment-selection` — 5 шагов выбора сегмента до интервью

**Аналитика и QA (6):**
- `analyst` — метрики платформ, benchmarks, learning loop
- `creative-critic` — оценка креативности и эмоций (0-100)
- `sales-critic` — оценка конверсионного потенциала (0-100)
- `structure-critic` — оценка логики и структуры (0-100)
- `learning-agent` — извлечение паттернов из сессий
- `qa-reviewer` — контроль качества перед публикацией

### Удалённые агенты (не мигрированы)
- `ai-operator` — функциональность встроена в CLAUDE.md
- `audience-template` — это шаблон файла, не агент
- `constructor-manager` — внутренний инструмент разработчика
- `customer-research/ai-automation` — устаревшие внешние сервисы

### Инфраструктура
- CLAUDE.md обновлён: таблица агентов ссылается на `.claude/agents/`
- README.md обновлён: добавлена таблица 21 агента, обновлена структура
- docs/update-guide.md обновлён: `.claude/agents/` в списке обновляемых компонентов
- docs/agents-guide.md обновлён: полное описание новой системы агентов
- Старые агенты в `agents/` сохранены для обратной совместимости

---

## v2.3 — 2026-03-14
### Скиллы
- 29 скиллов Claude Code (отдельный формат от OpenClaw)
- Общие references/ между платформами

### Инфраструктура
- Выделен как отдельный продукт в `products/claude-code/`
- GitHub-дистрибуция через `maximgalson/content-factory`

---

## v2.2 — 2026-03-10
- Content repurposer добавлен
- Shared-learnings + laozhang объединены

---

## v2.1 — 2026-03-09
- Две платформы в одном репо: Claude Code + OpenClaw
- Раздельные SKILL.md, общие references/

---

## v2.0 — 2026-03-07
- Полная реструктуризация
- 3 тарифа: конструктор / 5 агентов / VIP

---

## v1.0 — 2026-02-21
- Первый релиз
- Claude Code + OpenClaw editions
