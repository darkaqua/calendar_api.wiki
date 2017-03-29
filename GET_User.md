## User

`Devuele la información del usuario`

Solicitud

```
GET /User
```

Parametros

| Nombre | Tipo | Descripción |
|---|---|:--:|
| uuid | UUID | UUID del usuario del que se quiere recuperar informacion |

Respuesta

(Respuesta desde el mismo usuario)
```Json
{
    "valid": true,
    "user_uuid": "96d211ac-a7dd-4301-983d-2b386c227a11",
    "content": {
        "name": "Pablo G.",
        "username": "pagoru",
        "telephone": "666777888",
        "city": "",
        "postal_code": "",
        "email": "pagoru@gmail.com",
        "register_timestamp": "2017-03-22T15:58:47.000Z",
        "country": {
            "name": "España",
            "code": "ES"
        }
    }
}
```

(Respuesta desde otro usuario)
```Json
{
    "valid": true,
    "user_uuid": "96d211ac-a7dd-4301-983d-2b386c227a11",
    "content": {
        "name": "afeafas",
        "username": "pagoru2",
        "register_timestamp": "2017-03-23T14:52:27.000Z"
    }
}
```