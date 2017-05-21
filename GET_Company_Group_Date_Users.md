Solicitud
```
GET /Company/Group/Date/Users
```

Parametros

| Nombre | Tipo | Descripción |
|---|---|:--:|
| company_uuid | UUID | Identificador único de la compañia |
| group_id | integer | Identificador del grupo |
| date_id | integer | Identificador de la fecha |

Respuesta

```Json
[
   {
      "uuid": "68461be9-5e30-4ee4-9d5a-dd5ff652e6c8",
      "name": "EricGuapo",
      "username": "EricTest2",
      "register_timestamp": "2017-05-10T13:55:38.000Z"
   },
   {
      "uuid": "96d211ac-a7dd-4301-983d-2b386c227a11",
      "name": "Pablo G.",
      "username": "pagoru",
      "register_timestamp": "2017-03-22T15:58:47.000Z"
   }
]
```