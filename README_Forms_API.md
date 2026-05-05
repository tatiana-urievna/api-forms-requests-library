# Yandex Forms API v1 — Коллекция запросов

Коллекция HTTP-запросов для [Insomnia](https://insomnia.rest/), [Postman](https://www.postman.com/) и [Bruno](https://www.usebruno.com/) на основе официальной документации:  
**https://yandex.ru/support/forms/ru/api-ref/about**

## Содержимое

29 запросов в 9 папках, покрывающих все разделы публичного API Яндекс Форм v1.

| Папка | Запросов | Описание |
|---|---|---|
| Формы | 7 | Создание, получение, редактирование, удаление, публикация |
| Вопросы | 6 | CRUD для вопросов формы и перемещение по страницам |
| Ответы | 4 | Получение ответов, постраничная выгрузка, экспорт в файл |
| Заполнение формы | 1 | Отправка ответа в форму через API |
| Файлы | 2 | Загрузка и скачивание файлов для ответов |
| Изображения | 1 | Загрузка изображений для прикрепления к вопросам |
| Ключи | 6 | Управление наборами персональных ссылок (keysets) |
| Операции | 1 | Получение статуса фоновой задачи |
| Пользователи | 1 | Информация о текущем пользователе |

## Импорт в Insomnia

1. Открой Insomnia
2. **File → Import → From File**
3. Выбери `api-forms-requests-library.yaml`
4. Создай окружение: **Environments → Manage Environments** и добавь переменные:

```json
{
  "token": "<твой OAuth-токен>",
  "org_id": "<ID организации>"
}
```

---

## Импорт в Postman

Для Postman используй отдельный файл в нативном формате:  
**`api-forms-requests-library.postman_collection.json`**

1. Открой Postman
2. **Import → Upload Files** → выбери `api-forms-requests-library.postman_collection.json`
3. Postman создаст коллекцию с 9 папками и 29 запросами
4. Настрой переменные: **Environments → Add**

```json
{
  "base_url": "https://api.forms.yandex.net",
  "token": "<твой OAuth-токен>",
  "org_id": "<ID организации>"
}
```

---

## Импорт в Bruno

Bruno поддерживает импорт из Insomnia-формата:

1. Открой Bruno
2. **Import Collection → Insomnia v4**
3. Выбери `api-forms-requests-library.yaml`

---

## Переменные окружения

| Переменная | Описание | Пример |
|---|---|---|
| `token` | OAuth-токен | `y0__xAbc*****` |
| `org_id` | ID организации Яндекс 360 | `1234567890` |
| `cloud_org_id` | ID организации Yandex Cloud | `bpf*****` |

Заголовки в запросах:
- **Яндекс 360:** `Authorization: OAuth {{token}}` + `X-Org-Id: {{org_id}}`
- **Yandex Cloud:** `Authorization: Bearer {{iam_token}}` + `X-Cloud-Org-Id: {{cloud_org_id}}`

URL-плейсхолдеры (подставь реальные значения):
- `{surveyId}` — идентификатор формы, например `6800cd9202848f10b272a9cc`
- `{questionId}` — числовой идентификатор вопроса, например `72885`
- `{keysetId}` — числовой идентификатор набора ключей, например `4734`
- `{operationId}` — UUID операции, например `0946779c-6a57-4070-b062-5d7ebdb65142`

---

## Авторизация: OAuth 2.0

1. Перейди на [https://oauth.yandex.ru](https://oauth.yandex.ru/)
2. Создай приложение → **Для доступа к API или отладки**
3. Добавь разрешения:
   - `forms:read` — чтение данных
   - `forms:write` — создание, изменение, удаление
4. Получи токен по ссылке:
   ```
   https://oauth.yandex.ru/authorize?response_type=token&client_id=<ClientID>
   ```

Подробнее: [Как получить доступ к API Яндекс Форм](https://yandex.ru/support/forms/ru/api-ref/access)

---

## Генерация коллекций

Файлы коллекций генерируются Python-скриптами из curated-списка эндпоинтов.

```bash
python3 generate_forms_insomnia.py   # → api-forms-requests-library.yaml
python3 generate_forms_postman.py    # → api-forms-requests-library.postman_collection.json
```

Скрипты используют вендорный PyYAML из папки `.pip/` (не требует `pip install`).

---

## Базовый URL

```
https://api.forms.yandex.net/v1/
```

Документация: https://yandex.ru/support/forms/ru/api-ref/about
