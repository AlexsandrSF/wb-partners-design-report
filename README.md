# WB Partners Design — отчёт

Две страницы:

- https://alexsandrsf.github.io/wb-partners-design-report/ — вкладки «Типы работ», «Аллокация», «Объём»;
- https://alexsandrsf.github.io/wb-partners-design-report/load/ — «Загрузка» (только данные по загрузке: часы по дизайнерам и стримам).

Отчёт по задачам пространства «WB Partners Дизайн» (WB Tracker). В шапке обеих
страниц — фильтры «Проекты для расчёта» и «Фильтр по статусам» (селекты с
чекбоксами, по умолчанию все активны). Данные — выгрузка через Public API,
дата среза — в шапке страницы.

Репозиторий содержит только опубликованные страницы (`index.html`,
`load/index.html`) и этот файл. Пересборка и публикация — скриптами рабочей
папки AMA_dev: `fetch_tracker.py` → `tracker_to_csv.py` (точечное обновление
стрима — `refresh_stream.py`) → `make_focus_report.py` → `publish_focus_report.py`.
