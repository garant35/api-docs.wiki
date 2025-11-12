# Авторизация в API

**Метод:** `POST authorization`

### Параметры:

| Название           | Тип   | Обязателен | Описание                    |
|--------------------|--------|------------|-----------------------------|
| `authorizationCode`| string | да         | Код авторизации, выданный приложению |

### Ответ:

| Поле    | Тип   | Описание                                                        |
|---------|--------|-----------------------------------------------------------------|
| `token` | string | Токен для авторизации последующих запросов                      |
| `type`  | string | Тип токена, например `Bearer`                                   |
| `expiresAt`  | string | Срок жизни токена (возможно запросить индивидуальную настройку) |

## Пример:
POST /api/authorization.php HTTP/1.1
```
Content-Type: application/json

{
  "Request": {
    "RequestData": {
      "authorizationCode": "61720f2cdeed4b93cd229f0a27dc4f2f"
    }
  }
}
```

## Ответ:
```
{
  "Response": {
    "entity": {
      "token": "b8bbf7d8c08d3d67dcb16a9c6d4e27e6",
      "type": "Bearer",
      "expiresAt": "2025-11-11 15:02:00"
    },
    "errors": [],
    "warnings": []
  }
}
```