Solicitud

```
POST /Account/Payment
```

Parametros `JSON`

| Nombre | Tipo | Descripción |
|---|---|:--:|
| payment_id | int | Identificador del pago |

Respuesta
```Json
{
   "valid": true,
   "message": "Se ha realizado el pago con éxito"
}
```