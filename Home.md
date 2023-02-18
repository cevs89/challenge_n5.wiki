# Endpoint Available

Endpoint [Obtain Token](https://gist.github.com/cevs89/c93d27d48208c97bba698fea271057d0)

Endpoint [Upload Infraction (cargar_infraccion)](https://gist.github.com/cevs89/6e76b7d54a05eab4a6b5aca16a4769c3)

Endpoint [Report Infraction by Person (generar_informe)](https://gist.github.com/cevs89/b16fd79ca11e61cd906d2c88a9263bc6)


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