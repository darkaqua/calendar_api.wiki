Solicitud

```
PUT /Company/User
```

Parametros

| Nombre | Tipo | Descripción |
|---|---|---|
| company_uuid | uuid | Identificador único de la compañia |
| user_uuid | uuid | Identificador único del usuario |
| can_edit | bool | Si se permite al usuario poder editar el grupo o no |

Respuesta

```Json
{
   "valid": true,
   "message": "Se ha añadido al usuario con éxito"
}
```