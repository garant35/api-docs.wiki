# Поиск товара

**Метод:** `POST Search_v1`

## Параметры

| Параметр | Тип      | Обязателен | Описание                                                                                                      |
|-----------|----------|------------|---------------------------------------------------------------------------------------------------------------|
| `token` | `string` | да         | Токен, полученный на этапе авторизации                                                                        |
| `article` | `string` | да         | Номер запчасти для поиска                                                                                     |
| `original` | `string`    | нет        | Признак поиска с аналогами (`1` — только запрошенный артикл, `0` — искать аналоги), значение по умолчанию - `1` |
| `limit` | `string`    | нет        | Ограничение количества строк                                                                                  |

## Ответ

| Поле | Тип       | Описание                                       |
|------|-----------|------------------------------------------------|
| `id_tov` | `string`  | ID позиции для заказа                          |
| `name_cat` | `string`  | Наименование каталога поставщика               |
| `code_cat` | `string`  | Код по каталогу                                |
| `name_tov` | `string`  | Наименование товара                            |
| `cena_user` | `float`   | Цена потребителя                               |
| `office` | `string`  | Склад                                          |
| `ost` | `integer`  | Остаток на складе                              |
| `attach` | `integer`  | Минимальный заказ                              |
| `original` | `integer`  | Признак совпадения с поисковым артикулем       |
| `delivery_time` | `integer` | Ожидаемый срок поставки (в днях)               |
| `delivery_time_gar` | `integer` | Гарантированный срок поставки (в днях)         |
| `probability` | `integer` | Вероятность поставки, %                        |
| `comment` | `string`  | Дополнительные условия по работе с поставщиком |


## Пример запроса:
POST /api/search_v1.php HTTP/1.1

```
Content-Type: application/json
        
{
  "Request": {
    "RequestData": {
      "token": "5b21bc18b9bf402c6ded52f19e96d209",
      "article": "string",
      "original": "0",
      "limit": "0"
    }
  }
}
```

## Пример ответа:
Content-Type: application/json

```
    "Response": {
        "results": [
            {
                "id_tov": "111_2222_OC90",
                "name_cat": "KNECHT",
                "code_cat": "OC90",
                "name_tov": "Фильтр масляный",
                "cena_user": 333,
                "office": "АААА",
                "ost": 50,
                "attach": 0,
                "original": 1,
                "delivery_time": 1,
                "delivery_time_gar": 3,
                "probability": 88,
                "comment": "Возврат возможен по запросу."            }
        ],
        "errors": [],
        "warnings": []
    }
```
