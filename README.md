# Лабораторная работа: Git Hooks и CI/CD на GitHub Actions

Проект создан как готовый пример для лабораторной работы по темам:

1. зачем нужен CI/CD;
2. Git Hooks: `pre-commit`, `pre-push`;
3. настройка хуков, линтера и тестов;
4. GitHub Actions: workflow и YAML-файлы;
5. структура Pipeline;
6. Docker в Pipeline;
7. факультативно: автоматическое развертывание через SSH.

## Что внутри проекта

```text
cicd_lab_project/
├── app/                         # Исходный код Flask-приложения
│   └── main.py
├── tests/                       # Автоматические тесты pytest
│   └── test_app.py
├── .githooks/                   # Версионируемые Git hooks
│   ├── pre-commit
│   └── pre-push
├── .github/workflows/           # GitHub Actions workflows
│   ├── ci.yml
│   ├── docker-publish.yml
│   └── deploy.yml
├── deploy/
│   └── server-deploy-example.sh
├── scripts/
│   └── install-hooks.sh
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml
├── requirements.txt
├── .gitignore
├── README.md
└── REPORT.md
```

## 1. Как запустить проект локально

### Шаг 1. Распакуйте архив

Скачайте ZIP, распакуйте его и откройте папку проекта в терминале.

```bash
cd cicd_lab_project
```

### Шаг 2. Создайте виртуальное окружение

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Linux/macOS/Git Bash:

```bash
python3 -m venv .venv
. .venv/bin/activate
```

### Шаг 3. Установите зависимости

```bash
pip install -r requirements.txt
```

### Шаг 4. Запустите приложение

```bash
python -m app.main
```

Откройте в браузере:

```text
http://127.0.0.1:5000/
http://127.0.0.1:5000/health
```

## 2. Проверка линтера и тестов вручную

Линтер Ruff:

```bash
ruff check app tests
```

Тесты pytest:

```bash
pytest
```

Если обе команды проходят без ошибок, код готов к коммиту и отправке в GitHub.

## 3. Настройка Git Hooks

В Git обычная папка `.git/hooks/` не попадает в репозиторий. Поэтому в проекте используется папка `.githooks/`, которая хранится вместе с кодом.

### Шаг 1. Инициализируйте Git-репозиторий

```bash
git init
```

### Шаг 2. Подключите хуки

```bash
sh scripts/install-hooks.sh
```

Команда выполнит:

```bash
git config core.hooksPath .githooks
```

После этого Git будет брать хуки из папки `.githooks/`.

### Что делает `pre-commit`

Файл `.githooks/pre-commit` запускается перед созданием коммита:

```bash
ruff check app tests
pytest
```

Если линтер или тесты завершатся с ошибкой, коммит не будет создан.

### Что делает `pre-push`

Файл `.githooks/pre-push` запускается перед `git push`:

```bash
pytest
```

Если тесты упадут, код не отправится на GitHub.

## 4. Как загрузить проект на GitHub

### Шаг 1. Создайте пустой репозиторий

На GitHub нажмите:

```text
New repository → Repository name → Create repository
```

Например, имя репозитория:

```text
cicd_lab_project
```

### Шаг 2. Сделайте первый коммит

```bash
git add .
git commit -m "Initial CI/CD laboratory project"
```

Если хуки включены, перед коммитом автоматически запустятся Ruff и pytest.

### Шаг 3. Подключите удаленный репозиторий

Замените `USERNAME` на ваш логин GitHub:

```bash
git branch -M main
git remote add origin https://github.com/USERNAME/cicd_lab_project.git
git push -u origin main
```

## 5. Где смотреть GitHub Actions

После `git push` откройте репозиторий на GitHub и перейдите во вкладку:

```text
Actions
```

Там появится workflow `CI` из файла:

```text
.github/workflows/ci.yml
```

Pipeline состоит из двух jobs:

1. `lint-and-test` — установка Python, установка зависимостей, запуск линтера и тестов;
2. `docker-build` — сборка Docker-образа после успешных проверок.

## 6. Docker

### Собрать образ локально

```bash
docker build -t cicd-lab .
```

### Запустить контейнер

```bash
docker run -p 5000:5000 cicd-lab
```

### Запустить через Docker Compose

```bash
docker compose up -d --build
```

Проверка:

```text
http://127.0.0.1:5000/health
```

## 7. Публикация Docker-образа в GHCR

Файл `.github/workflows/docker-publish.yml` публикует образ в GitHub Container Registry.

Он запускается:

- вручную через `Actions → Docker publish to GHCR → Run workflow`;
- автоматически при пуше тега вида `v1.0.0`.

Создание тега:

```bash
git tag v1.0.0
git push origin v1.0.0
```

После выполнения образ будет доступен как:

```text
ghcr.io/USERNAME/cicd_lab_project:latest
```

## 8. Автодеплой через SSH, факультативно

Файл `.github/workflows/deploy.yml` показывает пример деплоя на сервер через SSH.

В GitHub нужно открыть:

```text
Settings → Secrets and variables → Actions → New repository secret
```

И добавить секреты:

```text
SERVER_HOST      IP-адрес или домен сервера
SERVER_USER      пользователь сервера
SERVER_SSH_KEY   приватный SSH-ключ
```

На сервере должен быть установлен Docker и должен находиться клон репозитория:

```bash
cd ~
git clone https://github.com/USERNAME/cicd_lab_project.git
cd cicd_lab_project
docker compose up -d --build
```

После этого деплой можно запускать вручную:

```text
Actions → Deploy over SSH → Run workflow
```

## 9. Что можно показать преподавателю

1. Скриншот структуры проекта.
2. Скриншот успешного `pytest`.
3. Скриншот успешного `ruff check app tests`.
4. Скриншот вкладки GitHub Actions с зеленой галочкой.
5. Скриншот работающего приложения в браузере.
6. Содержимое файлов `.githooks/pre-commit`, `.githooks/pre-push`, `.github/workflows/ci.yml`.
