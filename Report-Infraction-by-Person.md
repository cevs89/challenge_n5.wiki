# Report Infraction by Person (generar_informe)

URL_BASE : `"http://localhost or http://domain.com"`

### Get informations Infractions by Person.

URL: `URL_BASE + "/api/v1/report/infraction/<email>"`

Method: `GET`

## Header:

```javascript
Content-Type: application/json
Authorization: AllowAny
```

## Validate Fields:

| Field (params) | type data   |maxlength  | Required  |
| -----------|-----------------|-----------|-----------|
| email      | String          | 255        | YES       |


## Response:

### Success

```javascript
200 OK
[{
  "id": 2,
  "patent": "KZY447",
  "brand": "Volkswagen",
  "color": "Gris",
  "vehicle_type": "Car",
  "person": "carlos@gmail.com",
  "officer": "Officer Charles",
  "timestamp": "2023-02-17 20:30",
  "comment": "Exceso de velocidad"
}, {
  "id": 23,
  "patent": "KZY447",
  "brand": "Volkswagen",
  "color": "Gris",
  "vehicle_type": "Car",
  "person": "carlos@gmail.com",
  "officer": "Officer Charles",
  "timestamp": "2023-02-22 20:30",
  "comment": "Exceso de velocidad Otra vez"
}.....]
```
***

### Errors

**If sent an incorrect email**

```javascript
Request: "/api/v1/report/infraction/3333"

Status Code: 404 Not Found
msg:
[{
  "loc": ["email"],
  "msg": "value is not a valid email address",
  "type": "value_error.email"
}]
```

***
**If timestamp doesn't have the correct format:**

```javascript
Status Code: 404 Not Found
msg:

[{
  "loc": ["timestamp"],
  "msg": "invalid datetime format",
  "type": "value_error.datetime"
}]
```

***
If the account email  doesn't exists

```javascript

Status Code: 404 Not Found
{
  "detail": "Email: ssss@gmail.com Doesn't exists"
}
```



