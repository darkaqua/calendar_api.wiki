Solicitud

```
PUT /Company/Group/Date
```

Parametros `JSON`

| - | Nombre | Tipo | Descripción |
|---|---|---|---|
| | company_uuid | uuid | Identificador único de la compañia |
| | group_id | integer | Identificador del grupo |
| | title | String | Nombre de la fecha |
|-| description | String | Descripción del grupo |
| | datetime | Datetime | "dd/MM/yyyyy hh:mm" |
| | long_minutes | integer | Duración del evento en minutos |

Respuesta

```Json
{
   "valid": true,
   "date_id": 0
}
```