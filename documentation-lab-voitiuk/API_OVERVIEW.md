# Огляд API Calm Breath

Базова адреса: `http://localhost:3000/api`

Формат даних: **JSON**. Документація навчальна, наведено 3 приклади кінцевих точок.

![Архітектура](images/architecture.png)

## Кінцеві точки

| Метод | Шлях | Опис |
|---|---|---|
| GET | `/exercises` | Список дихальних вправ |
| GET | `/sessions` | Історія сеансів користувача |
| POST | `/sessions` | Зберегти завершений сеанс |

## GET /exercises

**Запит:**
```http
GET /api/exercises
```

**Відповідь `200 OK`:**
```json
[
  { "id": 1, "name": "Дихання 4-7-8", "durationMin": 3 },
  { "id": 2, "name": "Квадратне дихання", "durationMin": 5 }
]
```

## GET /sessions

**Запит:**
```http
GET /api/sessions
```

**Відповідь `200 OK`:**
```json
[
  { "id": 101, "date": "2026-12-10", "type": "meditation", "durationMin": 10 }
]
```

## POST /sessions

**Запит:**
```http
POST /api/sessions
Content-Type: application/json

{ "type": "meditation", "durationMin": 10 }
```

**Відповідь `201 Created`:**
```json
{ "id": 102, "date": "2026-12-13", "type": "meditation", "durationMin": 10 }
```

## Коди помилок

| Код | Значення |
|---|---|
| 200 | Успішно |
| 201 | Ресурс створено |
| 400 | Некоректний запит (наприклад, `durationMin` поза діапазоном 1–60) |
| 404 | Ресурс не знайдено |
| 500 | Внутрішня помилка сервера |
