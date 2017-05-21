Solicitud
```
DELETE /Company/Group/User
```

Parametros

| Nombre | Tipo | Descripción |
|---|---|:--:|
| company_uuid | UUID | Identificado único de la compañia |
| group_id | int | Identificador del grupo |
| user_uuid | UUID| Identificador del usuario |

Respuesta

```Json
{
   "valid": true,
   "message": "Se ha eliminado al usuario con éxito"
}
```