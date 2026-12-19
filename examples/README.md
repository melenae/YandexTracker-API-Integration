Рекомендуемый воспроизводимый сценарий и маппинг 38 реквизитов находятся в Postman: [коллекция](../postman/yandex-tracker-xlkanban.postman_collection.json) и [обезличенный шаблон окружения](../postman/yandex-tracker.postman_environment.example.json). Приложенные curl-запросы ниже — краткий smoke-test вручную.

# Примеры запросов к Tracker API v3

Это шаблоны, а не свидетельство успешного вызова из пользовательской среды. Требуются разрешённый API-доступ, токен и идентификатор организации. Сначала выполните запросы на тестовой очереди.

## Переменные окружения

Скопируйте `.env.example` в `.env` и заполните значения. Не коммитьте `.env`.

- `TRACKER_TOKEN`: OAuth-токен либо IAM-токен согласно типу организации.
- `TRACKER_AUTH_SCHEME`: `OAuth` или `Bearer`.
- `TRACKER_ORG_HEADER`: `X-Org-ID` либо `X-Cloud-Org-ID`.
- `TRACKER_ORG_ID`: ID организации.

## Проверка доступа

```sh
curl --fail-with-body --silent --show-error \
  -H "Authorization: ${TRACKER_AUTH_SCHEME} ${TRACKER_TOKEN}" \
  -H "${TRACKER_ORG_HEADER}: ${TRACKER_ORG_ID}" \
  https://api.tracker.yandex.net/v3/myself
```

## Создание тестовой задачи

```sh
curl --fail-with-body --silent --show-error \
  -X POST https://api.tracker.yandex.net/v3/issues \
  -H "Authorization: ${TRACKER_AUTH_SCHEME} ${TRACKER_TOKEN}" \
  -H "${TRACKER_ORG_HEADER}: ${TRACKER_ORG_ID}" \
  -H 'Content-Type: application/json' \
  --data '{"summary":"[API test] XLKanban integration","queue":{"key":"QUEUE_KEY"},"description":"Disposable integration smoke test"}'
```

## Добавление комментария

Подставьте ключ задачи, полученный в ответе создания.

```sh
curl --fail-with-body --silent --show-error \
  -X POST "https://api.tracker.yandex.net/v3/issues/${TRACKER_ISSUE_KEY}/comments" \
  -H "Authorization: ${TRACKER_AUTH_SCHEME} ${TRACKER_TOKEN}" \
  -H "${TRACKER_ORG_HEADER}: ${TRACKER_ORG_ID}" \
  -H 'Content-Type: application/json' \
  --data '{"text":"Comment sync smoke test"}'
```

Запишите HTTP status, время, обезличенный response и удалите тестовые данные по принятой процедуре. Не сохраняйте токен, email, персональные данные или внутренние адреса в issue/логах.


