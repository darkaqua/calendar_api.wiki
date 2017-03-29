## Account/Login

Solicitud

```
POST /Account/Login
```

Parametros

| Nombre | Tipo | Descripción |
|---|---|:--:|
| email | String | - |
| password | String | - |

Respuesta
```Json
{
    "valid": true,
    "client_id": "c69effc00619d50fd735cb09721221b68c81f6b7bcb063df590d5bd7c68c0d7b",
    "client_token": "471acf692b08612c2a9cb219491f4610c4af824adc391239f512105a83ec2312"
}
```
```Json
{
    "valid": false,
    "message": "El correo electrónico no esta registrado."
}
```