Solicitud
```
DELETE /Company/Group
```

Parametros - QUERY

| Nombre | Tipo | Descripción |
|---|---|:--:|
| company_uuid | UUID | Identificado único de la compañia |
| group_id | int | Identificador del grupo |

Respuesta

```Json
{
   "valid": true,
   "message": "Se ha eliminado el grupo con éxito"
}
```