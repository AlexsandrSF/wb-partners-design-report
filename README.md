# WB Partners Design — отчёт

Страница: https://alexsandrsf.github.io/wb-partners-design-report/

Отчёт по задачам пространства «WB Partners Дизайн» (WB Tracker): вкладки
«Типы работ», «Аллокация», «Объём», «Загрузка»; в шапке — фильтр по проектам, пересчитывающий
все вкладки. Данные — выгрузка через Public API, дата среза — в шапке страницы.

Репозиторий содержит только опубликованную страницу (`index.html`) и этот файл.
Пересборка и публикация — скриптами рабочей папки AMA_dev:
`fetch_tracker.py` → `tracker_to_csv.py` → `make_focus_report.py` →
`publish_focus_report.py`.
