Solicitud
```
GET /Company/Group/Users
```

Parametros

| Nombre | Tipo | Descripción |
|---|---|:--:|
| company_uuid | UUID | Identificador único de la compañia |
| group_id | integer | Identificador del grupo |

Respuesta

```Json
[
   {
      "uuid": "4abb7275-d717-4e7a-af66-a342408b6220",
      "name": "irene3",
      "username": "irene3",
      "register_timestamp": "2017-05-11T14:28:41.000Z"
   }
]
```