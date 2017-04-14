Solicitud

```
POST /Company/Invitation/Response
```

Parametros `JSON`

| Nombre | Tipo | Descripción |
|---|---|---|
| company_uuid | UUID | Identificador de la compañia |
| response | boolean | - |

Response

```JSON
{
    "valid": false,
    "message": "La solicitud no existe"
}
```