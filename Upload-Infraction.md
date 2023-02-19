# Upload Infraction (cargar_infraccion)

URL_BASE : `"http://localhost or http://domain.com"`

### Get informations users login.

URL: `URL_BASE + "/api/v1/infraction/"`

Method: `POST`

## Header:

```javascript
Content-Type: application/json
Authorization: Bearer token_officer_access
```

## Body Example:
```javascript
{
"patent": "KZY447",
"comment": "Exceso de velocidad",
"timestamp": "2023-02-17 20:30"
}
```

## Validate Fields:

| Field      | type data       |maxlength  | Required  |
| -----------|-----------------|-----------|-----------|
| patent     | String          | 60        | YES       |
| comment    | Text            | NA        | YES       |
| timestamp  | Datetime        | NA        | YES       |

Correct Forma for timestamp diel:

`2023-02-17 15:30`


## Response:

### Success

```javascript
200 OK
{
  "id": 2,
  "patent": "KZY447",
  "brand": "Volkswagen",
  "color": "Gris",
  "vehicle_type": "Car",
  "person": "carlos@gmail.com",
  "officer": "Officer Charles",
  "timestamp": "2023-02-17 20:30",
  "comment": "Exceso de velocidad"
}
```
***

### Errors

**If patent doesn't exists**

```javascript
Status Code: 404 Not Found
msg:

{
  "detail": "Vehicle Doesn't exists"
}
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
**If you will try to send other field into the body**

```javascript

**Incorrect Body**
{
"patent": "KZY447",
"comment": "Exceso de velocidad",
"timestamp": "2023-02-17 15:30",
"others": "ddd"
}
```

```javascript

Status Code: 404 Not Found
[{
  "loc": ["others"],
  "msg": "extra fields not permitted",
  "type": "value_error.extra"
}]
```
***
**if you send a limit max_length in patent value**

```javascript
Status Code: 404 Not Found

[{
  "loc": ["patent"],
  "msg": "ensure this value has at most 60 characters",
  "type": "value_error.any_str.max_length",
  "ctx": {
    "limit_value": 60
  }
}]
```


