## Estructura JSON

Al realizar una petición HTTP, el servicio retornara un JSON con la siguiente estructura:
```json
{
  "href": "https://api.bsale.cl/v1/price_lists/3.json",
  "id": "3",
  "name": "LISTA USD",
  "description": null,
  "state": 0,
  "coin": {
    "href": "https://api.bsale.cl/v1/coins/3.json",
    "id": "3"
  },
  "details": {
    "href": "https://api.bsale.cl/v1/price_lists/3/details.json"
  }
}
```
- **href**, url de la lista de precio (String).
- **id**, identificador único de la lista de precio (Integer).
- **name**, nombre de la lista de precio (String).
- **state**, estado de la lista de precio indica si esta activo(0) o inactivo (1) (Boolean).
- **coin**, nodo que indica la moneda que utiliza la lista de precio.
- **details**, nodo que indica los detalles de la lista de precio.

## GET listas de precio

* `GET /v1/price_lists.json` retornara todas las listas de precio.

####Parametros

- *limit*, limita la cantidad de items de una respuesta JSON, si no se envía el limit es 25.
- *offset*, permite paginar los items de una respuesta JSON, si no se envía el offset es 0.
- *fields*, solo devolver atributos específicos de un recurso
- *expand*, permite expandir instancias y colecciones.
- *name*, Permite filtrar por nombre de la lista de precio.
- *coinid*, filtra por la moneda.
- *state*, boolean (0 o 1) indica si las listas de precio están activas(0) inactivas (1).

####Ejemplos

* `GET /v1/price_lists.json?limit=10&offset=0`
* `GET /v1/price_lists.json?fields=[name,description,state]`
* `GET /v1/price_lists.json?coinid=1`
* `GET /v1/price_lists.json?expand=[coin,details]`

####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/price_lists.json",
  "count": 3,
  "limit": 25,
  "offset": 0,
  "items": [
    {
      "href": "https://api.bsale.cl/v1/price_lists/1.json",
      "id": "1",
      "name": "Lista Base",
      "description": "",
      "state": 0,
      "coin": {
        "href": "https://api.bsale.cl/v1/coins/1.json",
        "id": "1"
      },
      "details": {
        "href": "https://api.bsale.cl/v1/price_lists/1/details.json"
      }
    },
    {
      "href": "https://api.bsale.cl/v1/price_lists/2.json",
      "id": "2",
      "name": "Lista UF",
      "description": "",
      "state": 0,
      "coin": {
        "href": "https://api.bsale.cl/v1/coins/2.json",
        "id": "2"
      },
      "details": {
        "href": "https://api.bsale.cl/v1/price_lists/2/details.json"
      }
    },
    {
      "href": "https://api.bsale.cl/v1/price_lists/3.json",
      "id": "3",
      "name": "LISTA USD",
      "description": null,
      "state": 0,
      "coin": {
        "href": "https://api.bsale.cl/v1/coins/3.json",
        "id": "3"
      },
      "details": {
        "href": "https://api.bsale.cl/v1/price_lists/3/details.json"
      }
    }
  ]
}
```
## GET una lista de precio

* `GET /v1/price_lists/3.json` retornara un cliente específico.

####Parametros

- *expand*, permite expandir instancias y colecciones.

####Ejemplos

* `GET /v1/price_lists/3.json?expand=[details, coin]`

####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/price_lists/3.json",
  "id": "3",
  "name": "LISTA USD",
  "description": null,
  "state": 0,
  "coin": {
    "href": "https://api.bsale.cl/v1/coins/3.json",
    "id": "3"
  },
  "details": {
    "href": "https://api.bsale.cl/v1/price_lists/3/details.json"
  }
}
```
## GET detalles de una lista de precio

* `GET /v1/price_lists/3/details.json`

####Parametros

- *expand*, permite expandir instancias y colecciones.
- *variantid*, filtra por el identificador de la variante (Integer)
- *code*, filtra por el SKU de la variante (String).
- *barcode*, filtra por el codigo de barras de la variante (String).

####Ejemplos

* `GET /v1/price_lists/3/details.json?expand=[variant]`
* `GET /v1/price_lists/3/details.json?variantid=149`
* `GET /v1/price_lists/3/details.json?code=12345`
* `GET /v1/price_lists/3/details.json?barcode=45412431`

####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/price_lists/3/details.json",
  "count": 114,
  "limit": 4,
  "offset": 0,
  "items": [
    {
      "href": "https://api.bsale.cl/v1/price_lists/3/details/349.json",
      "id": 349,
      "priceListId": 3,
      "variantId": 149,
      "variantValue": "1.0"
    },
    {
      "href": "https://api.bsale.cl/v1/price_lists/3/details/350.json",
      "id": 350,
      "priceListId": 3,
      "variantId": 83,
      "variantValue": "1.0"
    },
    {
      "href": "https://api.bsale.cl/v1/price_lists/3/details/351.json",
      "id": 351,
      "priceListId": 3,
      "variantId": 78,
      "variantValue": "1.0"
    },
    {
      "href": "https://api.bsale.cl/v1/price_lists/3/details/352.json",
      "id": 352,
      "priceListId": 3,
      "variantId": 169,
      "variantValue": "50.0"
    }
  ],
  "next": "https://api.bsale.cl/v1/price_lists/3/details.json?limit=25\u0026offset=25"
}
```
## GET un detalle de una lista de precio

* `GET /v1/price_lists/3/details/349.json`
```json
{
  "href": "https://api.bsale.cl/v1/price_lists/3/details/349.json",
  "id": 349,
  "priceListId": 3,
  "variantId": 149,
  "variantValue": "1.0"
}
```
## GET cantidad de listas de precio

* `GET /v1/price_lists/count.json`
```json
{
  "count": 3
}
```
## PUT un detalle de una lista de precio

* `PUT /v1/price_lists/19/details/1412.json`

Se debe enviar un Json con la siguiente esctructura.
```json
{
  "variantValue": 2000,
  "id": 1412
}
```
####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/price_lists/19/details/1412.json",
  "variantValue": 2000.0,
  "variant": {
    "href": "https://api.bsale.cl/v1/variant/351.json",
    "id": "351"
  },
  "id": 1412
}
```