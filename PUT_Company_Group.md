Solicitud

```
PUT /Company/Group
```

Parametros - JSON

| - | Nombre | Tipo | Descripción |
|---|---|---|---|
| | company_uuid | uuid | Identificador único de la compañia |
| | name | String | Nombre del grupo |
|-| description | String | Descripción del grupo |

Respuesta

```Json
{
   "valid": true,
   "group_id": 0
}
```