# Архитектура

Три сервиса, каждый в своём репозитории: backend на Go, ML-сервис на Python, мобильное приложение на Flutter.

```mermaid
flowchart LR
    subgraph Client["Клиент"]
        App["Flutter-приложение<br/>en / ru / kk"]
    end
    subgraph Server["Сервер"]
        API["Backend API<br/>Go, Gin"]
        DB[("MySQL 8.0")]
        Files[("Фото на диске<br/>/uploads")]
    end
    subgraph ML["ML-сервис"]
        Detect["/detect<br/>ансамбль YOLO26m ×4 + WBF"]
        Anon["/anonymize<br/>модель номеров, ONNX"]
    end

    App -- "REST/JSON, JWT" --> API
    API --> DB
    API --> Files
    API -- "при загрузке фото" --> Anon
    API -- "анализ объявления, в фоне" --> Detect
    App -- "сканер ИИ" --> Detect
```

## Backend

Слои, зависимости идут только вниз:

```
HTTP (Gin)      handlers      разбор запроса, коды ответа
                middleware    JWT, роли, чёрный список токенов, CORS, rate limit, логирование
Логика          service       бизнес-правила и проверки прав
Данные          repository    GORM, MySQL
Интеграция      ml            HTTP-клиенты ML-сервиса: детекция и размытие номеров
```

Безопасность:
- пароли хранятся как bcrypt-хеши;
- access-токен живёт 15 минут, refresh-токен 7 дней; при выходе refresh-токен отзывается, access-токен попадает в чёрный список;
- ограничение частоты по IP: на весь API 120 запросов с пополнением 2 в секунду, на вход и регистрацию 10 запросов с пополнением 1 за 6 секунд;
- роли client, worker, admin проверяются в middleware и в сервисах.

## Данные

```mermaid
erDiagram
    users ||--o{ vehicles : "публикует"
    users ||--o{ favorites : ""
    users ||--o{ refresh_tokens : ""
    vehicles ||--o{ vehicle_photos : ""
    vehicles ||--o{ favorites : ""
    vehicles ||--o{ vehicle_views : ""
    vehicles ||--o{ vehicle_analyses : "история анализов"
    vehicles ||--o{ paint_readings : "замеры ЛКП"
    vehicle_analyses ||--o{ damage_detections : ""
    vehicle_photos ||--o{ damage_detections : ""
    damage_labels ||--o{ damage_detections : "справочник классов"
    damage_detections ||--o{ detection_feedbacks : "«ИИ ошибся»"
```

- **Результат анализа** хранится в `vehicle_analyses`: статус, версия модели, число повреждений, текст ошибки. Каждая найденная рамка лежит в `damage_detections`: класс, уверенность, серьёзность, координаты в долях кадра и в пикселях, ссылка на фото.
- **Кэш статуса.** `vehicles.analysis_status` дублирует статус последнего анализа, чтобы лента могла фильтровать «Проверено ИИ» без соединения таблиц.
- **Справочник классов.** Подписи классов на русском вынесены в `damage_labels`, а не повторяются в каждой рамке.
- **Миграции.** Схема создаётся через GORM AutoMigrate. Для ручного развёртывания есть SQL-миграции 001–008.

## Поток: загрузка фото

```mermaid
sequenceDiagram
    participant A as Приложение
    participant B as Backend
    participant M as ML-сервис
    A->>B: POST /api/vehicles/:id/photos (multipart)
    loop каждое фото
        B->>M: POST /anonymize (таймаут 30 с)
        alt номера найдены
            M-->>B: 200, JPEG с размытыми номерами
        else номеров нет
            M-->>B: 204
        else ML-сервис недоступен
            M-->>B: ошибка
            Note over B: сохраняется оригинал, plates_checked = false
        end
        B->>B: сохранить файл и запись в vehicle_photos
    end
    B-->>A: 201, список фото
```

Фото, которые не удалось проверить, администратор обрабатывает позже одним запросом (`POST /api/admin/photos/blur-plates`).

## Поток: ИИ-анализ объявления

```mermaid
sequenceDiagram
    participant A as Приложение
    participant B as Backend
    participant D as MySQL
    participant M as ML-сервис
    A->>B: POST /api/vehicles/:id/analyze
    B->>D: проверить фото и что анализ не идёт; analysis_status = pending
    B-->>A: 202 Accepted
    Note over B: фоновая задача, таймаут 10 минут
    B->>D: vehicle_analyses: processing
    loop фото ракурсов (или фото объявления, если их нет)
        B->>M: POST /detect
        M-->>B: рамки, классы, уверенность, серьёзность
        B->>D: damage_detections
    end
    B->>D: completed (или failed, если ни одно фото не проверено)
    loop пока pending / processing
        A->>B: GET /api/vehicles/:id/analyses/latest
    end
    B-->>A: анализ с рамками
```

## Мобильное приложение

```
models      объявление, анализ, детекция, ЛКП, пользователь
services    HTTP-клиенты backend и ML-сервиса, каталог марок, рыночные данные (демо)
providers   авторизация, избранное, тема (provider)
screens     лента, карточка с ИИ-слоем, отчёт, форма из 5 шагов, сканер, избранное, профиль
widgets     рамки повреждений поверх фото, анимация сканирования, карта ЛКП, график цены
```

Рамки приходят в долях кадра (0–1), поэтому приложение пересчитывает их под любой размер и обрезку фото на экране. Цвет рамки зависит от серьёзности, подпись — класс на языке интерфейса и уверенность в процентах.

## Развёртывание

Backend и MySQL запускаются через Docker Compose, там же есть веб-сборка приложения на nginx. ML-сервис запускается отдельно: ему нужны веса моделей и, желательно, GPU. Публичного развёртывания пока нет.
