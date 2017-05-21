Solicitud
```
DELETE /Company/Group/User
```

Parametros

| Nombre | Tipo | Descripción |
|---|---|:--:|
| company_uuid | UUID | Identificado único de la compañia |
| group_id | int | Identificador del grupo |
| date_id | int | Identificador de la fecha |

Respuesta

```Json
{
   "valid": true,
   "message": "Se ha eliminado la fecha con éxito"
}
```