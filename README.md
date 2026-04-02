cat > README.md << 'EOF'
# Название проекта

Краткое описание проекта: цели, функциональность, стек технологий.

## Структура веток (Git Flow)

- `main` – стабильный продакшен-код
- `develop` – интеграционная ветка для разработки
- `feature/*` – новые возможности
- `release/*` – подготовка релизов
- `hotfix/*` – срочные исправления

## Инструкция по запуску

### Требования
- Python 3.9+
- Git

### Установка и запуск

1. Клонировать репозиторий:
   ```bash
   git clone https://github.com/username/my-project.git
   cd my-project
   python -m venv venv
source venv/bin/activate   # Linux/macOS
venv\Scripts\activate      # Windows
pip install -r requirements.txt
python main.py
