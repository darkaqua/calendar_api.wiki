Solicitud
```
DELETE /Company/Group/User
```

Parametros `QUERY`

| Nombre | Tipo | Descripción |
|---|---|:--:|
| company_uuid | uuid | Identificador único de la compañia |
| group_id | integer| Identificador del usuario |
| user_uuid | uuid | Identificador único del usuario |

Respuesta

```Json
{
   "valid": true,
   "message": "Se ha eliminado al usuario con éxito"
}
```