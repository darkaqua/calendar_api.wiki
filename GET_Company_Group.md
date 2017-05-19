Solicitud
```
GET /Company/Group
```

Parametros

| Nombre | Tipo | Descripción |
|---|---|:--:|
| company_uuid | UUID | Identificador único de la compañia |
| group_id | integer | Identificador del grupo |

Respuesta

```Json
{
   "id": 0,
   "company_uuid": "82542ca3-42c6-4764-83ef-566f7c344bec",
   "name": "group test 1",
   "description": "test descripcion",
   "creation": "2017-04-12T15:50:23.000Z",
   "can_edit": 1
}
```