Solicitud
```
GET /Company/Group/Dates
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
      "id": 0,
      "group_id": 0,
      "company_uuid": "0aa7b5a2-2d91-4636-82f2-adbd27ec9a73",
      "title": "Quedada masiva de clientes",
      "description": "test descripcion",
      "datetime": "2017-05-15T15:13:00.000Z",
      "long_minutes": 20,
      "can_edit": 1
   },
   {
      "id": 1,
      "group_id": 0,
      "company_uuid": "0aa7b5a2-2d91-4636-82f2-adbd27ec9a73",
      "title": "Quedada masiva de clientes",
      "description": "test descripcion",
      "datetime": "2017-05-15T15:13:00.000Z",
      "long_minutes": 20,
      "can_edit": 1
   },
   {
      "id": 2,
      "group_id": 0,
      "company_uuid": "0aa7b5a2-2d91-4636-82f2-adbd27ec9a73",
      "title": "Quedada masiva de clientes",
      "description": "test descripcion",
      "datetime": "2017-05-15T15:13:00.000Z",
      "long_minutes": 20,
      "can_edit": 1
   }
]
```