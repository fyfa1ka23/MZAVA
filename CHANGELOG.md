Changelog
Усі суттєві зміни в цьому проєкті документуються в цьому файлі.
Формат базується на Keep a Changelog, а проєкт дотримується Semantic Versioning.
[Unreleased]
Added
Файли стандартів спільноти («Healthy Contributions»): LICENSE (MIT), CONTRIBUTING.md, CODE_OF_CONDUCT.md.
Розширено документацію у README.md з інструкціями запуску та посиланнями на правила проєкту.
Структуровано CHANGELOG.md із секцією [Unreleased].
[1.0.0] - 2026-11-28
Added
Базова структура Python-пакету mzava (pyproject.toml, src/mzava/__init__.py).
Шаблони для Issue (.github/ISSUE_TEMPLATE/) та Pull Request (.github/pull_request_template.md).
CI/CD воркфлоу для перевірки PR (pr-build.yml), автоматичних релізів (release.yml) та композитний action (create-release).
