# Upload Infraction (cargar_infraccion)

URL_BASE : `"http://localhost or http://domain.com"`

### Get informations users login.

URL: `URL_BASE + "/api/v1/infraction/"`

Method: `POST`

### Header:

```javascript
Content-Type: application/json
Authorization: Bearer token_officer_access
```

### Body Example:
```javascript
{
"patent": "KZY447",
"comment": "Exceso de velocidad",
"timestamp": "2023-02-17 20:30"
}
```

### Validate Fields:

| Field      | type data       |maxlength  | Required  |
| -----------|-----------------|-----------|-----------|
| patent     | String          | 60        | YES       |
| comment    | Text            | NA        | YES       |
| timestamp  | Datetime        | NA        | YES       |


### Response:

**Success**

```javascript
200 OK
{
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

**Errors**

