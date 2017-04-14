Solicitud

```
PUT /Company/Group/User
```

Parametros - JSON

| Nombre | Tipo | Descripción |
|---|---|---|
| company_uuid | uuid | Identificador único de la compañia |
| group_id | integer| Identificador del usuario |
| user_uuid | uuid | Identificador único del usuario |
| can_edit | bool | Si se permite al usuario poder editar el grupo o no |

Respuesta

```Json
{
   "valid": true,
   "message": "Se ha añadido al usuario con éxito"
}
```