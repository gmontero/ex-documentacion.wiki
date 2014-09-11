## Estructura JSON

Al realizar una petición HTTP, el servicio retornara un JSON con la siguiente estructura:
```json
{
  "href": "https://api.bsale.cl/v1/product_types/2.json",
  "id": 2,
  "name": "APPS Recurrente",
  "isEditable": 1,
  "state": 0,
  "imagestionCategoryId": 0,
  "prestashopCategoryId": 0
}
```
- **href**, url del tipo de producto (String).
- **id**, identificador único del tipo de producto (Integer).
- **name**, nombre del del tipo de producto (String).
- **isEditable**, indica si el tipo de producto se puede editar No(0) o Si (1) (Boolean)..
- **state**, estado del tipo de producto activo(0) o inactivo (1) (Boolean).
- **imagestionCategoryId**, identificador en imagestion (Integer).
- **prestashopCategoryId**, identificador en prestashop (Integer) .

## GET lista de tipos de producto

* `GET /v1/product_types.json` retornara todos los tipos de producto.

####Parametros

- *limit*, limita la cantidad de items de una respuesta JSON, si no se envía el limit es 25.
- *offset*, permite paginar los items de una respuesta JSON, si no se envía el offset es 0.
- *fields*, solo devolver atributos específicos de un recurso
- *expand*, permite expandir instancias y colecciones.
- *name*, Permite filtrar por nombre tipo producto.
- *state*, boolean (0 o 1) indica si los tipos de producto están activos(0) inactivos(1).

####Ejemplos

* `GET /v1/product_types.json?limit=10&offset=0`
* `GET /v1/product_types.json?fields=[name,state]`

####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/product_types.json",
  "count": 7,
  "limit": 25,
  "offset": 0,
  "items": [
    {
      "href": "https://api.bsale.cl/v1/product_types/3.json",
      "id": 3,
      "name": "APPS One Time",
      "isEditable": 1,
      "state": 0,
      "imagestionCategoryId": 0,
      "prestashopCategoryId": 0
    },
    {
      "href": "https://api.bsale.cl/v1/product_types/2.json",
      "id": 2,
      "name": "APPS Recurrente",
      "isEditable": 1,
      "state": 0,
      "imagestionCategoryId": 0,
      "prestashopCategoryId": 0
    },
    {
      "href": "https://api.bsale.cl/v1/product_types/4.json",
      "id": 4,
      "name": "Desarrollo One Time",
      "isEditable": 1,
      "state": 0,
      "imagestionCategoryId": 0,
      "prestashopCategoryId": 0
    },
    {
      "href": "https://api.bsale.cl/v1/product_types/7.json",
      "id": 7,
      "name": "Desarrollo Recurrente",
      "isEditable": 1,
      "state": 0,
      "imagestionCategoryId": 0,
      "prestashopCategoryId": 0
    },
    {
      "href": "https://api.bsale.cl/v1/product_types/6.json",
      "id": 6,
      "name": "Plataforma One Time",
      "isEditable": 1,
      "state": 0,
      "imagestionCategoryId": 0,
      "prestashopCategoryId": 0
    },
    {
      "href": "https://api.bsale.cl/v1/product_types/5.json",
      "id": 5,
      "name": "Plataforma Recurrente",
      "isEditable": 1,
      "state": 0,
      "imagestionCategoryId": 0,
      "prestashopCategoryId": 0
    },
    {
      "href": "https://api.bsale.cl/v1/product_types/1.json",
      "id": 1,
      "name": "Sin Tipo",
      "isEditable": 0,
      "state": 0,
      "imagestionCategoryId": 0,
      "prestashopCategoryId": 0
    }
  ]
}
```
## GET un tipo de producto

* `GET /v1/product_types/2.json` retornara un tipo de producto específico.

####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/product_types/2.json",
  "id": 2,
  "name": "APPS Recurrente",
  "isEditable": 1,
  "state": 0,
  "imagestionCategoryId": 0,
  "prestashopCategoryId": 0
}
```

## GET productos de un tipo de producto

* `GET /v1/product_types/3/products.json`
```json
{
  "href": "https://api.bsale.cl/v1/products.json",
  "count": 2,
  "limit": 25,
  "offset": 0,
  "items": [
    {
      "href": "https://api.bsale.cl/v1/products/2.json",
      "id": 2,
      "name": "Asesoria Informatica Imagestion Capacitacion",
      "description": "",
      "classification": 1,
      "ledgerAccount": "",
      "costCenter": "",
      "allowDecimal": 1,
      "stockControl": 0,
      "printDetailPack": 0,
      "state": 0,
      "prestashopProductId": 0,
      "presashopAttributeId": 0,
      "product_type": {
        "href": "https://api.bsale.cl/v1/product_types/3.json",
        "id": "3"
      }
    },
    {
      "href": "https://api.bsale.cl/v1/products/49.json",
      "id": 49,
      "name": "Etravel Capacitacion",
      "description": "",
      "classification": 1,
      "ledgerAccount": "",
      "costCenter": "",
      "allowDecimal": 1,
      "stockControl": 0,
      "printDetailPack": 0,
      "state": 0,
      "prestashopProductId": 0,
      "presashopAttributeId": 0,
      "product_type": {
        "href": "https://api.bsale.cl/v1/product_types/3.json",
        "id": "3"
      }
    }
  ]
}
```

## GET cantidad de tipos de producto

* `GET /v1/product_types/count.json`
```json
{
  "count": 1926
}
```