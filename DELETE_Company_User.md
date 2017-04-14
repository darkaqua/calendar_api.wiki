Solicitud
```
DELETE /Company/User
```

Parametros - QUERY

| Nombre | Tipo | Descripción |
|---|---|:--:|
| user_uuid | UUID | Identificador único del usuario |
| company_uuid | UUID | Identificado único de la compañia |

Respuesta

```Json
{
   "valid": true,
   "message": "Se ha eliminado al usuario con éxito"
}
```