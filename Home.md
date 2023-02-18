# Endpoint Available

Endpoint [Obtain Token](https://github.com/cevs89/challenge_n5/wiki/Obtain-Token)

Endpoint [Upload Infraction (cargar_infraccion)](https://github.com/cevs89/challenge_n5/wiki/Upload-Infraction)

Endpoint [Report Infraction by Person (generar_informe)](https://github.com/cevs89/challenge_n5/wiki/Report-Infraction-by-Person)

***
# Initial requirements [IMPORTANT]
### 1.- Create a Person
You has to will create a Person register.

> You can create it in: `/admin/apps_api/personcitizen/`

### 2.- Create a Vehicle

You has to will create a Vehicle register and make relations with Person.

> You can create it in: `/admin/apps_api/vehicle/`

### 3.- Create a Officer

You has to will create a Officer register.

**When you did create a officer, the system will create auto a token access that you need for the authentication requests**

> you can create it in: `/admin/apps_api/personofficer/`

***

## General errors of the entire API

***

### Status: `405 Method Not Allowed`

Method incorrect the petition
```javascript
{
  "detail": "Method \'METHOD' not allowed."
}
```
***

### Status: `415 Unsupported Media Type`

Does not exists the header accept type

```javascript
{
  "detail": "Unsupported media type \"text/plain;charset=UTF-8\" in request."
}
```
****

### Status: `400 Bad Request`

if the json is badly written with a coma of more.

```javascript
{
  "detail": "JSON parse error - Expecting property name enclosed in double quotes: line 8 column 1 (char 182)"
}
```
***

### Status: `401 Unauthorized`

Do not was send an token
```javascript
{
  "detail": "Authentication credentials were not provided."
}
```