## Company/Invitation/Response

`Permite dar una respuesta a la posible invitación de la compañia`

Solicitud

```
POST /Company/Invitation/Response
```

Parametros

| Nombre | Tipo | Descripción |
|---|---|---|
| company_uuid | UUID | Identificador de la compañia |
| response | boolean | - |

Response

```JSON
{
    "valid": false,
    "message": "La solcitud no existe"
}
```