Solicitud

```
POST /Company/Invitation/Invite
```

Parametros `JSON`

| Nombre | Tipo | Descripción |
|---|---|---|
| company_uuid | UUID | Identificador de la compañia |
| username | String | Nombre unico del usuario |
| can_edit | bool | Si el usuario tiene permisos de edición o no |

Respuesta

```Json
{
    "valid": true,
    "message": "Se ha enviado la solicitud a Test1!"
}
```