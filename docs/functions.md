# Справочник функций

Движок находится в ячейке **4** блокнота. Основной класс — `BookEngine`; обычная точка входа — `book = open_book()`. Запускайте примеры в той же сессии после настройки ключа, хранилища и книги. Вызовы планирования, написания и редакторских агентов обращаются к платному API.

## Открытие проекта

| Функция | Параметры | Назначение |
| --- | --- | --- |
| `open_book` | `settings=None, root=None, client=None, project=None, resume=False, rebuild=False` | Создать или открыть проект. При `resume=True` использовать сохранённые настройки. |
| `list_projects` | `root=None` | Показать проекты в корне хранения и вернуть список имён. |

```python
book = open_book()  # настройки из ячейки 3
book.status()
print(book.next_step())
```

## Планирование и написание

| Метод | Параметры | Назначение |
| --- | --- | --- |
| `book.plan` | `force=False` | Подготовить стиль, память импортированных глав, библию истории и план. |
| `book.build_style_guide` | `force=False` | Создать руководство по стилю; `force=True` запускает повторную подготовку. |
| `book.write` | `chapters=None, outage_retries=3, outage_wait=300` | Написать незавершённые главы; можно передать список номеров. Есть повторные попытки после сбоев. |
| `book.resume` | `continue_after_plan=False, assemble=True` | Продолжить подготовку или написание по сохранённому состоянию; при завершении собрать книгу. |
| `book.rewrite_chapter` | `n, instruction="", mode="revise"` | Доработать главу по инструкции; `mode="rewrite"` — написать заново. |
| `book.replan_from` | `n, instruction` | Изменить план начиная с выбранной главы. |

```python
book.plan()
# Перед написанием прочитайте plan/outline.md.
book.write(chapters=[1])
book.rewrite_chapter(1, "Усиль конфликт в заключительной сцене", mode="revise")
```

Черновики, рецензии, планы сцен и память хранятся отдельно. Ограничение числа правок не гарантирует достижения порога оценки: движок выбирает лучшую доступную версию. При `MAX_REVISION_ROUNDS=0` главы сохраняются без рецензирования.

## Импорт рукописи

```python
book.import_manuscript(
    count,
    count_means="total",
    split="auto",
    pattern="",
    finish_last=False,
    new_chapter_words=0,
    notes="",
    genre="",
    audience="",
    check_only=False,
)
```

Рукопись сначала загружается через ячейку **5b** в `inputs/manuscript/` проекта.

| Параметр | Значение |
| --- | --- |
| `count` | Число глав: итоговое или добавляемое, в зависимости от `count_means`. |
| `count_means` | `"total"` — общее число глав; `"new"` — сколько добавить. |
| `split` | `"auto"`, `"by heading pattern"`, `"by length"`, `"one file = one chapter"`. Внутренние эквиваленты последних трёх: `"pattern"`, `"length"`, `"files"`. |
| `pattern` | Регулярное выражение для собственного шаблона заголовков. |
| `finish_last` | Сначала дописать последнюю импортированную главу. |
| `new_chapter_words` | Целевой объём новых глав; `0` — ориентир на среднюю длину авторских глав. |
| `notes`, `genre`, `audience` | Указания для продолжения, жанр и аудитория. |
| `check_only` | Показать разбиение без обращения к API. |

Поддерживаются DOCX, FB2, EPUB, TXT, MD и PDF. Из ZIP читается первый подходящий файл; несколько отдельных файлов обрабатываются в алфавитном порядке. Для PDF нужен текстовый слой: OCR не предусмотрен. Автоматическое разбиение ищет заголовки и номера глав, иначе использует объём текста.

Импорт нормализует переносы и абзацы. После начала написания продолжения заменить импорт нельзя: потребуется новый проект или работа с текущим планом.

## Состояние и расходы

| Метод | Параметры | Назначение |
| --- | --- | --- |
| `book.next_step` | — | Вернуть следующий шаг строкой. |
| `book.status` | — | Показать состояние глав и расходы. |
| `book.budget_plan` | `target=None, budget=None, calibrate_from=None, plans=None` | Сравнить планы моделей и расчётный бюджет. |
| `book.estimate` | — | Показать прогноз для текущего плана моделей. |
| `book.cost_report` | — | Показать расходы по агентам, моделям и главам. |

Прогноз использует встроенные тарифы и журналы полученных ответов. Это расчёт приложения; фактическое списание контролируется у провайдера API.

## Сборка и скачивание

| Метод | Параметры | Назначение |
| --- | --- | --- |
| `book.assemble` | `formats=("md", "docx", "epub", "txt"), with_blurb=True, with_audit=False` | Собрать выбранные форматы и отчёт качества. Аннотация и аудит требуют API. |
| `book.download` | — | Создать ZIP проекта; в Colab предложить скачивание. |

```python
book.assemble(formats=["md", "docx", "epub", "txt"], with_blurb=False, with_audit=False)
book.download()
```

ZIP проекта включает пользовательские входные файлы, главы, промпты и журналы. Перед передачей архива другим людям проверьте его содержимое.

## Файлы проекта

По умолчанию проекты сохраняются на Google Drive в `FableBooks/<project_name>/`. Некоторые файлы появляются только при использовании соответствующей функции.

```text
FableBooks/<project_name>/
├── config.json
├── state.json
├── prompt_pack_template.md
├── inputs/
│   ├── prompts/
│   ├── styles/
│   ├── samples/
│   ├── materials/
│   └── manuscript/
├── plan/
│   ├── style_guide.md
│   ├── style_profile.md
│   ├── bible.json
│   ├── bible.md
│   ├── outline_v1.json
│   ├── outline_review.json
│   ├── outline.json
│   ├── outline.md
│   ├── author_chapter_NN.md
│   ├── manuscript_front_matter.md
│   └── scenes/chNN.json
├── chapters/chNN.md
├── drafts/
│   ├── chNN_vV.md
│   ├── chNN_vV.partial.md
│   └── chNN_polish.partial.md
├── reviews/
│   ├── chNN_vV.json
│   └── chNN_vV_<critic>.json
├── memory/
│   ├── summaries.json
│   └── ledger.json
├── logs/
│   ├── calls.jsonl
│   └── run.log
├── export/
│   ├── <book>.md
│   ├── <book>.txt
│   ├── <book>.docx
│   ├── <book>.epub
│   ├── blurb.md
│   ├── book_audit.md
│   ├── quality_report.md
│   └── <project_name>_project.zip
└── archive/
```

В опубликованном репозитории эта рабочая папка отсутствует. Исходный блокнот размещён без изменений; справочник описывает его код и не заменяет проверку API в рабочем окружении.
