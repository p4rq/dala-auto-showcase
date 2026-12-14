# API

REST API backend. Все пути, кроме `/health`, начинаются с `/api`. Аутентификация: заголовок `Authorization: Bearer <access-токен>`.

Колонка «Роль»: **все** — без входа; **вошедший** — любая роль (client, worker, admin); **владелец** — автор объявления.

## Роли

| Роль | Как получить | Что может |
|---|---|---|
| client | регистрация | смотреть объявления, избранное, отчёты ИИ, отмечать ошибки ИИ |
| worker | создаёт admin | всё, что client, плюс публиковать и редактировать объявления, загружать фото, запускать анализ, вносить подтверждённые замеры ЛКП |
| admin | повышение worker | всё, что worker, плюс управление работниками и пользователями, статистика, выгрузка отметок для дообучения, догоняющее размытие номеров |

## Эндпоинты

### Аутентификация

| Метод | Путь | Роль | Описание |
|---|---|---|---|
| POST | `/auth/register` | все | регистрация, роль client |
| POST | `/auth/login` | все | вход: access- и refresh-токен |
| POST | `/auth/refresh` | все | новый access-токен по refresh-токену |
| POST | `/auth/forgot-password` | все | запрос сброса пароля |
| POST | `/auth/reset-password` | все | новый пароль по токену сброса |
| POST | `/auth/change-password` | вошедший | смена пароля |
| POST | `/logout` | вошедший | выход: токены отзываются |
| GET, PUT | `/profile` | вошедший | профиль |
| GET | `/stats` | вошедший | счётчики профиля |

### Объявления и фото

| Метод | Путь | Роль | Описание |
|---|---|---|---|
| GET | `/vehicles` | все | список с фильтрами (марка, год, цена, статус анализа) и пагинацией |
| GET | `/vehicles/:id` | все | объявление; просмотр засчитывается, если передан токен |
| GET | `/vehicles/:id/photos` | все | фото объявления |
| GET | `/my-vehicles` | вошедший | свои объявления |
| POST | `/vehicles` | worker, admin | создать объявление |
| PUT | `/vehicles/:id` | worker, admin | изменить, в том числе отметить проданным |
| DELETE | `/vehicles/:id` | worker, admin | удалить |
| POST | `/vehicles/:id/photos` | worker, admin, владелец | загрузить фото (multipart), номера размываются |
| POST | `/vehicles/:id/ai-photos` | worker, admin, владелец | фото ракурсов: front, back, left, right, top |
| DELETE | `/vehicles/:id/photos/:photo_id` | worker, admin, владелец | удалить фото |
| DELETE | `/photos/:id` | worker, admin, владелец | удалить фото по id |

### ИИ-анализ и отзывы

| Метод | Путь | Роль | Описание |
|---|---|---|---|
| POST | `/vehicles/:id/analyze` | worker, admin | запустить анализ, ответ 202 |
| GET | `/vehicles/:id/analyses` | вошедший | история анализов |
| GET | `/vehicles/:id/analyses/latest` | вошедший | последний анализ с рамками |
| GET | `/damage-labels` | все | справочник классов повреждений |
| POST | `/analyses/:id/feedback` | вошедший | отметить ошибку ИИ: ложная находка, неверный класс, пропуск |
| GET | `/analyses/:id/feedback` | вошедший | свои отметки по анализу |
| DELETE | `/feedback/:id` | вошедший, автор | отозвать отметку |

### Толщина ЛКП и избранное

| Метод | Путь | Роль | Описание |
|---|---|---|---|
| GET | `/vehicles/:id/paint` | все | замеры по 11 деталям кузова |
| PUT | `/vehicles/:id/paint` | worker, admin, владелец | внести замеры; замеры worker помечаются как подтверждённые |
| POST | `/favorites` | вошедший | добавить в избранное |
| GET | `/favorites` | вошедший | список избранного |
| DELETE | `/favorites/:vehicle_id` | вошедший | убрать из избранного |

### Администрирование

| Метод | Путь | Роль | Описание |
|---|---|---|---|
| POST | `/admin/workers` | admin | создать работника |
| GET | `/admin/workers` | admin | список работников |
| DELETE | `/admin/workers/:id` | admin | удалить работника |
| PUT | `/admin/workers/:id/promote` | admin | сделать работника администратором |
| GET | `/admin/users` | admin | пользователи |
| GET, DELETE | `/admin/users/:id` | admin | пользователь: просмотр, удаление |
| GET | `/admin/stats` | admin | статистика системы |
| GET | `/admin/feedback` | admin | выгрузка отметок «ИИ ошибся» для дообучения |
| POST | `/admin/photos/blur-plates` | admin | размыть номера на фото, пропущенных при загрузке |
| GET | `/health` | все | проверка работы сервиса |

## Примеры

Значения в примерах условные.

### Создание объявления

```http
POST /api/vehicles
Authorization: Bearer <access-токен работника>
Content-Type: application/json
```

```json
{
  "make": "Toyota",
  "model": "Camry",
  "generation": "XV70",
  "year": 2020,
  "mileage": 45000,
  "price": 12500000,
  "body_type": "Sedan",
  "fuel_type": "Gasoline",
  "transmission": "Automatic",
  "exterior_color": "Silver",
  "condition": "Good",
  "owner_comment": "Один владелец, сервисная история"
}
```

Ответ `201 Created`:

```json
{
  "success": true,
  "message": "vehicle created successfully",
  "data": {
    "id": 27,
    "make": "Toyota",
    "model": "Camry",
    "generation": "XV70",
    "year": 2020,
    "mileage": 45000,
    "price": 12500000,
    "status": "active",
    "analysis_status": "not_analyzed",
    "owner_id": 3
  }
}
```

Поля `owner_id`, `status` и `analysis_status` задаёт сервер.

### Запуск анализа

```http
POST /api/vehicles/27/analyze
Authorization: Bearer <access-токен работника>
```

Ответ `202 Accepted`. Анализ идёт в фоне:

```json
{
  "success": true,
  "message": "analysis started",
  "vehicle_id": 27,
  "backbone": "yolo26",
  "method": "detection"
}
```

### Результат анализа

```http
GET /api/vehicles/27/analyses/latest
Authorization: Bearer <access-токен>
```

Ответ `200 OK`:

```json
{
  "success": true,
  "data": {
    "id": 41,
    "vehicle_id": 27,
    "status": "completed",
    "backbone": "yolo26",
    "method": "detection",
    "model_version": "yolo26m-cardd-ens4-wbf-2026.12",
    "total_damages": 1,
    "detections": [
      {
        "id": 305,
        "analysis_id": 41,
        "photo_id": 118,
        "label": "dent",
        "confidence": 0.87,
        "severity": "moderate",
        "bbox_x1": 0.322, "bbox_y1": 0.332, "bbox_x2": 0.512, "bbox_y2": 0.492,
        "bbox_x1_px": 412.0, "bbox_y1_px": 318.5, "bbox_x2_px": 655.2, "bbox_y2_px": 471.9,
        "damage_label": { "label": "dent", "label_ru": "Вмятина" }
      }
    ]
  }
}
```

Статусы анализа: `pending` → `processing` → `completed` или `failed`. Координаты `bbox_*` даны в долях кадра (0–1), `bbox_*_px` — в пикселях исходного фото.

## API ML-сервиса

Backend вызывает ML-сервис по HTTP с ключом в заголовке `X-API-Key`.

| Метод | Путь | Описание |
|---|---|---|
| GET | `/health` | статус и версия модели |
| GET | `/info` | состав ансамбля, порог по умолчанию, метрики |
| POST | `/detect` | одно фото → рамки, класс, уверенность, серьёзность; параметры `conf` (0.05–0.95), `method` (detection, segmentation) |
| POST | `/detect-batch` | до пяти ракурсов за один запрос |
| POST | `/anonymize` | фото с размытыми номерами (200, JPEG) или 204, если номеров нет |

Файл, который не удаётся прочитать как изображение, получает ответ 422, а не 500. Тогда backend помечает фото как непроверенное.
