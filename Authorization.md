# Авторизация в API

**Метод:** `POST /authorization`

## Параметры:

- `authorizationCode` — строка авторизационного кода

## Ответ:

```json
{
  "Response": {
    "entity": {
      "token": "string",
      "type": "Bearer"
    },
    "errors": [],
    "warnings": []
  }
}
```

## Пример:
```POST /authorization?json HTTP/1.1
Content-Type: application/json

{
  "Request": {
    "RequestData": {
      "authorizationCode": "SAIUUCJIAMEJHFIUA33SA"
    }
  }
}
```

## Ответ:
```
{
  "Response": {
    "entity": {
      "token": "n439fn3nn2jsoasmnsh437dnbc94b48cb",
      "type": "Bearer"
    },
    "errors": [],
    "warnings": []
  }
}

```