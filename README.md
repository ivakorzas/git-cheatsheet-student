
## Содержание
- Основные понятия
- Быстрая инициализация проекта
- Работа с коммитами
- Ветки (branching)
- Работа с удалённым репозиторием (GitHub)
- Частые сценарии (merge, rebase, cherry-pick, revert)
- Полезные команды и советы

---

## Основные понятия
- **repository (repo)** — хранилище кода.
- **commit** — снимок изменений; имеет SHA.
- **branch** — ветка разработки (например: `main`, `feature/x`).
- **remote** — удалённый репозиторий (обычно `origin`).
- **push / pull / fetch** — отправка и получение изменений.
- **merge / rebase** — способы объединения веток.

## Быстрая инициализация проекта
```bash
# создать папку и инициализировать git
mkdir my-git-cheats && cd my-git-cheats
git init
# создать .gitignore (пример)
echo "node_modules/" > .gitignore
# добавить файлы и закоммитить
git add .
git commit -m "Initial commit"
