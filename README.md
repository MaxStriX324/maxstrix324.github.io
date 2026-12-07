# MaxStriX324 — personal website

Исходный код моего персонального сайта: **[maxstrix324.github.io](https://maxstrix324.github.io/)**.

Я — **Максим Стародуб (MaxStriX324)**. Инженер-схемотехник, самодельщик и разработчик. Основные интересы — embedded systems, силовая электроника, электропривод, автомобильная техника, автоматизация и путешествия.

## Структура

- **Главная** — краткое знакомство, направления работы, избранные проекты, путешествия и публичные ресурсы;
- **About** — подробная биография: от первых программ и автомобильных проектов до профессиональной схемотехники и электропривода;
- **Privacy** — информация о статистике и настройках согласия;
- **Проекты** — каталог `/project/`, обзорная страница семейства [AVTOSTAR](https://maxstrix324.github.io/project/avtostar/) и страницы Road, Home и ECU, Flyback Transformer Designer, KiCad Component Library, автомобильных и программных разработок;
- **Автоматизация лаборатории** — пять утилит: KiCad BOM → ChipDip, SVG → LaserGRBL, DRL → CNC3018, STM32 ST-Link Flasher и архив измерений Rigol;
- **Библиотека KiCad** — отдельный публичный репозиторий символов, посадочных мест и предварительных 3D-моделей: [kicad-component-library](https://github.com/MaxStriX324/kicad-component-library);

## Темы

`C/C++` · `STM32` · `ESP32` · `ESP8266` · `Python` · `Kotlin` · `CAN/CANopen` · `Modbus` · `RS-485` · `KiCad` · `Power Electronics` · `Electric Drives` · `EV` · `Automotive` · `Automation`

## Отдельный веб-проект

**900 рук** — бесплатная афиша мероприятий Саратовской области. Проект включает веб-приложение, PostgreSQL, Docker, Caddy и self-hosted инфраструктуру на отдельном Linux-сервере. Публичный сервис: [900pyk.club](https://900pyk.club/).

## Технически

Сайт намеренно остаётся простым:

- чистые HTML и CSS;
- адаптивная вёрстка;
- без фреймворков и обязательного JavaScript;
- Google Analytics 4 и Яндекс.Метрика с отдельными ID личного сайта; аналитические скрипты загружаются только после согласия посетителя;
- публикация через GitHub Pages.

## Публичные ресурсы

- [GitHub](https://github.com/MaxStriX324)
- [Habr](https://habr.com/ru/users/MaxStriX324/)
- [DRIVE2](https://www.drive2.ru/users/maxstrix324/)
- [Пикабу](https://pikabu.ru/@MaxStriX324)
- [YouTube](https://www.youtube.com/@MaxStriX324)
- [RUTUBE](https://rutube.ru/channel/6327951/)
- [Дзен](https://dzen.ru/maxstrix324)
- [Instagram](https://www.instagram.com/maxstrix324/)
- [Telegram](https://t.me/MaxStriX324)
- [VK](https://vk.ru/maxstrix324)
- [StrixGarage64](https://vk.com/strixgarage64)

Подробные страницы проектов включают `/project/kicad-bom-chipdip/` и `/project/stm32-stlink-flasher/`. Технические инструкции и актуальные ограничения поддерживаются в README соответствующих репозиториев.

## Превью проектов и статусы

Первый экран главной страницы ориентирован на инженерные проекты и открытые инструменты. В каталоге проекты разделены по подтверждённой стадии: работающий продукт, опытный образец, концепция, исследование или исторический проект. Статус не заменяет документацию об испытаниях.

Для публикации ссылок в мессенджерах используются локальные PNG-карточки 1200×630 из `assets/social/` с названием проекта. Это **оформленные превью**, не скриншоты программ; реальные изображения WorkBalance и «900 рук» остаются внутри соответствующих страниц и не подменяются макетами.

Проверки `tests/test_portfolio_presentation.py` подтверждают наличие OpenGraph и Twitter Card, корректный размер превью, ссылки и статусы без зависимости от сторонних библиотек.

## GitHub About и темы репозиториев

Единый список рекомендуемых `description`, `homepage` и `topics` для 11 публичных репозиториев: [`data/github-about.json`](data/github-about.json). Инструкция: [`docs/GITHUB_ABOUT.md`](docs/GITHUB_ABOUT.md).

```bash
python scripts/sync_github_about.py --show
python scripts/sync_github_about.py --check   # требуется gh auth
python scripts/sync_github_about.py --apply   # только по решению владельца
```

`--apply` использует установленный GitHub CLI и учётную запись владельца. Коммит документации **не изменяет GitHub About автоматически**; подключённый к чату GitHub API не имеет действия для записи этих полей.

## Единый реестр лабораторных проектов

Источник данных для **пяти публичных лабораторных утилит** — [`data/lab-tools.json`](data/lab-tools.json).
Из него скрипт [`scripts/sync_lab_catalog.py`](scripts/sync_lab_catalog.py) формирует:

- карточку лаборатории на главной `index.html`;
- пять карточек на странице `project/index.html`;
- пять подробных карточек `project/lab-automation/index.html`;
- раздел «Автоматизация лаборатории» в **отдельном профильном репозитории** `MaxStriX324/MaxStriX324`, если передать путь к его README.

После обновления `data/lab-tools.json` клонируйте **оба** репозитория в соседние каталоги:

```bash
git clone https://github.com/MaxStriX324/maxstrix324.github.io.git
git clone https://github.com/MaxStriX324/MaxStriX324.git
cd maxstrix324.github.io
python scripts/sync_lab_catalog.py --write --profile-readme ../MaxStriX324/README.md
python scripts/sync_lab_catalog.py --check --profile-readme ../MaxStriX324/README.md
python -m unittest discover -s tests -p "test_lab_catalog_sync.py" -v
```

Скрипт изменяет только участки между маркерами `LAB_TOOLS_GENERATED_START` и `LAB_TOOLS_GENERATED_END`. Остальная разметка сайта и профиль GitHub остаются без изменений. Команда без аргументов выполняет только проверку, ничего не записывая. Создавайте отдельные коммиты/PR в каждом репозитории: Python-скрипт **не публикует и не пушит файлы автоматически**.

GitHub Actions проверяет соответствие **карточек сайта** реестру в PR. После публикации в `main` дополнительно сверяет профильный README в ветке `main` другого репозитория. Поэтому при первом включении системы **сначала следует принять PR профиля, затем PR сайта**; иначе межрепозиторная проверка покажет рассинхронизацию. Запуск Actions зависит от доступности GitHub runner и квоты минут.

Остальные страницы — описания аппаратных проектов, фото, сведения о готовности, аналитика и sitemap — поддерживаются отдельно. Для нового инструмента с собственной страницей нужно добавить её HTML и URL в `sitemap.xml`; скрипт не создаёт такие страницы автоматически и не подменяет проверки электрооборудования.

## Аналитика личного сайта

Все HTML-страницы подключают `assets/analytics.js`. Для личного сайта настроены отдельные счётчики: GA4 `G-L18YE7WY1F` и Яндекс.Метрика `113706082` (не путать с 900pyk.club). Аналитика запускается только после явного согласия посетителя. Согласие можно отозвать в футере, тогда страница перезагружается. Для отчётов по переходам на репозитории в Метрике отдельно зарегистрируйте JavaScript-цель `github_repository_click`, в GA4 при необходимости зарегистрируйте пользовательский параметр события `repository`. Режим Вебвизора и запись сеансов выключены.

## Актуальность проектов

По состоянию на 8 декабря 2026 года портфолио дополнено страницами AVTOSTAR Road, AVTOSTAR Home, AVTOSTAR ECU, Flyback Transformer Designer и KiCad Component Library. Для AVTOSTAR Road явно указана стадия прототипа и незавершённой интеграции; для Home — незавершённые аппаратные испытания; ECU обозначен как концепция, а Flyback Designer — как ранний прототип. Для ПАЗ-3206 и Nissan Leaf сохранены сведения из опубликованных материалов DRIVE2. Эти сведения обновляются вручную; приватный архив публикаций не подключён к публичному сайту.

## Фотографии проектов

Для страниц `/project/paz-3206/` и `/project/nissan-leaf-hv/` фотографии извлечены из собственных сохранённых PDF-публикаций DRIVE2. Файлы WebP размещены локально в `assets/projects/` и не зависят от внешнего CDN. Для фотографий сохранены названия исходных PDF и страницы. Отдельная автоматизация импорта более качественных оригиналов для серии о переносе двери находится в `scripts/import_drive2_photos.py`.
