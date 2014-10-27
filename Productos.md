## Estructura JSON

Al realizar una petición HTTP, el servicio retornara un JSON con la siguiente estructura:
```json
{
  "href": "https://api.bsale.cl/v1/products/62.json",
  "id": 62,
  "name": "Activox Desarrollo Controles de Cambio",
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
    "href": "https://api.bsale.cl/v1/product_types/4.json",
    "id": "4"
  }
}
```
- **href**, url del producto (String).
- **id**, identificador único del producto (Integer).
- **name**, nombre del producto (String).
- **description**, descripción del producto (String).
- **classification**, indica la clase del producto 0 es producto, 1 es servicio y 3 si es un pack o promocion(Integer).
- **ledgerAccount**, cuenta contable del producto (String).
- **costCenter**, centro de costo del producto (String).
- *allowDecimal*, indica si el producto permite trabajar con decimales No(0) o Si (1) (Boolean).
- **stockControl**, indica si el producto controlara stock No(0) o Si (1) (Boolean).
- **printDetailPack**, indica si se muestra el detalle del pack No(0) o Si (1) (Boolean).
- **state**, estado del producto activo(0) o inactivo (1) (Boolean).
- **prestashopProductId**, identificador del producto en prestashop en el caso de existir la integración.
- **presashopAttributeId**, identificador del producto en prestashop en el caso de existir la integración.
- **product_type**, nodo que indica la relación con el tipo de producto.

## GET lista de productos

* `GET /v1/products.json` retornara todos los productos.

####Parametros

- *limit*, limita la cantidad de items de una respuesta JSON, si no se envía el limit es 25.
- *offset*, permite paginar los items de una respuesta JSON, si no se envía el offset es 0.
- *fields*, solo devolver atributos específicos de un recurso
- *expand*, permite expandir instancias y colecciones.
- *name*, Permite filtrar por nombre del producto.
- *ledgeraccount*, filtra por cuenta contable de los productos.
- *costcenter*, filtra centro de costo de los productos.
- *producttypeid*, filtra por tipo de producto.
- *state*, boolean (0 o 1) indica si los productos están activos(0) inactivos (1).

####Ejemplos

* `GET /v1/products.json?limit=10&offset=0`
* `GET /v1/products.json?fields=[name,ledgeraccount,description]`
* `GET /v1/products.json?producttypeid=1`
* `GET /v1/products.json?expand=[product_type]`

####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/products.json",
  "count": 53,
  "limit": 25,
  "offset": 0,
  "items": [
    {
      "href": "https://api.bsale.cl/v1/products/62.json",
      "id": 62,
      "name": "Activox Desarrollo Controles de Cambio",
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
        "href": "https://api.bsale.cl/v1/product_types/4.json",
        "id": "4"
      }
    },
    {
      "href": "https://api.bsale.cl/v1/products/30.json",
      "id": 30,
      "name": "Activox Hosting",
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
        "href": "https://api.bsale.cl/v1/product_types/5.json",
        "id": "5"
      }
    },
    {
      "href": "https://api.bsale.cl/v1/products/29.json",
      "id": 29,
      "name": "Activox Soporte",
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
        "href": "https://api.bsale.cl/v1/product_types/7.json",
        "id": "7"
      }
    }
  ]
}
```
## GET un producto

* `GET /v1/products/62.json` retornara un producto específico.

####Parametros

- *expand*, permite expandir instancias y colecciones.

####Ejemplos

* `GET /v1/products/62.json?expand=[product_type]`

####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/products/62.json",
  "id": 62,
  "name": "Activox Desarrollo Controles de Cambio",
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
    "href": "https://api.bsale.cl/v1/product_types/4.json",
    "id": "4"
  }
}
```
## GET variantes de un producto

* `GET /v1/products/62/variants.json`
```json
{
  "href": "https://api.bsale.cl/v1/variants.json",
  "count": 1,
  "limit": 25,
  "offset": 0,
  "items": [
    {
      "href": "https://api.bsale.cl/v1/variants/149.json",
      "id": 149,
      "description": "Base",
      "unlimitedStock": 1,
      "allowNegativeStock": 0,
      "state": 0,
      "barCode": "abx-01",
      "code": "abx-01",
      "imagestionCenterCost": null,
      "imagestionAccount": null,
      "imagestionConceptCod": null,
      "imagestionProyectCod": null,
      "imagestionCategoryCod": 0,
      "imagestionProductId": 0,
      "serialNumber": 0,
      "prestashopCombinationId": 0,
      "prestashopValueId": 0,
      "product": {
        "href": "https://api.bsale.cl/v1/products/62.json",
        "id": "62"
      }
    }
  ]
}
```
## GET cantidad de productos

* `GET /v1/products/count.json`
```json
{
  "count": 53
}
```
## POST un producto

* `POST /v1/products.json`

Se debe enviar un Json con la siguiente estructura.
```json
{
  "name": "Calcetines",
  "description": "Multiples colores de calcetines",
  "allowDecimal": 0,
  "ledgerAccount": "Calcetas",
  "costCenter": "23",
  "stockControl": 1  
}
```
####Respuesta
```json
{
  "stockControl": 1,
  "name": "Calcetines",
  "ledgerAccount": "Calcetas",
  "href": "https://api.bsale.cl/v1/products/97.json",
  "prestashopProductId": 0,
  "presashopAttributeId": 0,
  "costCenter": "23",
  "printDetailPack": 0,
  "product_type": {
    "href": "https://api.bsale.cl/v1/product_types/1.json",
    "id": "1"
  },
  "classification": 1,
  "description": "Multiples colores de calcetines",
  "id": 97,
  "state": 0,
  "allowDecimal": 0
}
```
## PUT un producto

* `PUT /v1/products/67.json`

Se debe enviar un Json con la siguiente esctructura.
```json
{
  "id":"97",
  "name": "Calcetines de Mujer", 
}
```
####Respuesta
```json
{
  "stockControl": 1,
  "name": "Calcetines de Mujer",
  "ledgerAccount": "Calcetas",
  "href": "https://api.bsale.cl/v1/products/97.json",
  "prestashopProductId": 0,
  "presashopAttributeId": 0,
  "costCenter": "23",
  "printDetailPack": 0,
  "product_type": {
    "href": "https://api.bsale.cl/v1/product_types/1.json",
    "id": "1"
  },
  "classification": 1,
  "description": "Multiples colores de calcetines",
  "id": 97,
  "state": 0,
  "allowDecimal": 0
}
```
## DELETE un producto virtualmente

* `DELETE /v1/products/97.json` cambia el estado del producto.
```json
{
  "href": "https://api.bsale.cl/v1/products/97.json",
  "id": 97,
  "name": "Calcetines",
  "description": "Multiples colores de calcetines",
  "classification": 1,
  "ledgerAccount": "Calcetas",
  "costCenter": "23",
  "allowDecimal": 0,
  "stockControl": 1,
  "printDetailPack": 0,
  "state": 1,
  "prestashopProductId": 0,
  "presashopAttributeId": 0,
  "product_type": {
    "href": "https://api.bsale.cl/v1/product_types/1.json",
    "id": "1"
  }
}
```