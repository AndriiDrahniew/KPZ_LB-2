# Практичноа робота №11

### Мета
Автоматизувати збірку Docker-образу фронтенд-додатку та його публікацію в реєстр пакетів GitHub Container Registry (GHCR) при кожному пуші в гілку `main`.

---

## 1. Виконання курсів GitHub Skills

Було пройдено навчальні курси від GitHub для ознайомлення з основами Actions та Packages.

- **Hello GitHub Actions**: (https://github.com/AndriiDrahniew/skills-hello-github-actions)
- **Publish Packages**: (https://github.com/AndriiDrahniew/skills-publish-packages)

---

## 2. Налаштування власного CI/CD Workflow

### Репозиторій з виконаним завданням
Посилання на прект 
**(https://github.com/AndriiDrahniew/LB8)**

---

### Конфігурація CI/CD Workflow

Для реалізації автоматизації у директорії `.github/workflows/` було створено файл **`publish.yml`**.

**Вміст файлу `.github/workflows/publish.yml`:**

```
name: Frontend Docker Build

on:
  workflow_dispatch:
  push:
    branches:
      - main
      - feature/*

permissions:
  contents: read
  packages: write

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Install pnpm, dependencies and build
        run: |
          npm install -g pnpm
          pnpm install
          pnpm run build

      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Set lowercase image name
        run: |
          echo "IMAGE_NAME=ghcr.io/$(echo ${{ github.repository_owner }} | tr '[:upper:]' '[:lower:]')/$(echo ${{ github.event.repository.name }} | tr '[:upper:]' '[:lower:]')" >> $GITHUB_ENV
        
      - name: Build and push Docker image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ env.IMAGE_NAME }}


```

### Результати
В результаті виконання роботи були набуті навички налаштування автоматичної неперервної інтеграції. Після коміту в репозиторій GitHub Actions автоматично зібрав проект і опублікував Docker-образ.
