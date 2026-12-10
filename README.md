# TaskManager API

REST API менеджера задач на Django REST Framework: CRUD задач с прикреплением файла.

## Стек

Python, Django 5.2, Django REST Framework, Simple JWT (аутентификация), SQLite.

## Модель Task

`title`, `description`, `file` (необязательное вложение), `owner`, `created_at`.

## Эндпоинты

| Метод | Путь |
|---|---|
| GET | `/api/task-list/` |
| POST | `/api/task-create/` |
| GET | `/api/task-detail/<id>/` |
| PUT/PATCH | `/api/task-update/<id>/` |
| DELETE | `/api/task-delete/<id>/` |

## Запуск

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r req.txt
python manage.py migrate
python manage.py runserver
```

## Лицензия

[MIT](LICENSE)
