Solicitud

```
PUT /Company/Group/Date/User
```

Parametros

| Nombre | Tipo | Descripción |
|---|---|---|
| company_uuid | uuid | Identificador único de la compañia |
| group_id | integer| Identificador del usuario |
| date_id | integer| Identificador de la fecha |
| user_uuid | uuid | Identificador único del usuario |
| can_edit | bool | Si se permite al usuario poder editar el grupo o no |

Respuesta

```Json
{
   "valid": true,
   "message": "Se ha añadido al usuario con éxito"
}
```