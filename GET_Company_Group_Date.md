Solicitud
```
GET /Company/Group/Date
```

Parametros

| Nombre | Tipo | Descripción |
|---|---|:--:|
| company_uuid | UUID | Identificador único de la compañia |
| group_id | integer | Identificador del grupo |
| date_id | integer | Identificador de la fecha |

Respuesta

```Json
{
   "id": 0,
   "group_id": 0,
   "company_uuid": "0aa7b5a2-2d91-4636-82f2-adbd27ec9a73",
   "title": "Quedada masiva de clientes",
   "description": "test descripcion",
   "datetime": "2017-05-15T15:13:00.000Z",
   "long_minutes": 20,
   "can_edit": 1
}
```