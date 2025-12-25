## Установка зависимостей

```bash
uv sync --all-extras
```

```bash
uv sync --group dev --group git --group build
```

## Workflow инкрементации версий через commitizen и доставка пакетов через hatch-vcs

1. **Создание и работа с веткой**
    - Создаем новую ветку от `dev` и работаем над задачей:
      ```bash
      git checkout dev
      git pull
      git checkout -b branch-name/your-feature
      ```
    - Все коммиты делаем в формате Conventional Commits:
        - Через `cz`(предоставляет удобный интерфейс для создания коммита):
          ```bash
          git add . # (или укажите конкретные файлы)
          uv run cz c
          ```
        - Через `git`:
          ```bash
          git add . # (или укажите конкретные файлы)
          git commit -m "feat: добавить новую функцию X"
          ```
    - Статья-шпаргалка: https://habr.com/ru/articles/867012/
    - Документация по формату: https://www.conventionalcommits.org/ru/v1.0.0/

2. **Создание Merge Request (MR)**
    - Создаем MR в `dev`. Сквош коммит должен быть запрещен в проекте.
    - На этапе MR прогоняются автоматические проверки: `ruff` и `mypy` (если подключен темплейт).

3. **Автобамп в `dev`**
    - Темплейт https://gitlab.abgroup.tech/main/template/common_gitlab_ci/-/blob/main/commitizen/commitizen.yaml
    - После успешного мержа MR в `dev` срабатывает **autobump** Commitizen.
    - Ченджлог не меняется (`update_changelog_on_bump = false`).
    - Инкрементируется пререлиз (`prerelease_offset = 1`).

4. **Слияние `dev` в `main` и релиз**
    - После слияния `dev` в `main`:
        - Собирается **Ченджлог**.
        - Формируется **релизная версия** (пререлизный постфикс `rc` отрезается).

5. **Поддержка ветки `dev` после релиза**
    - После слияния в `main` обновляем `dev` и разрешаем конфликты при необходимости:
      ```bash
      git checkout dev
      git pull
      git merge main
      ```

6. **Сборка и публикация пакета в Nexus**
   Осущется темплейтом https://gitlab.abgroup.tech/main/template/common_gitlab_ci/-/blob/main/uv/package.yml