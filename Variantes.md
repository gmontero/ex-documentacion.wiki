## Estructura JSON

Al realizar una petición HTTP, el servicio retornara un JSON con la siguiente estructura:
```json
{
  "href": "https://api.bsale.cl/v1/variants/5730.json",
  "id": 5730,
  "description": "360",
  "unlimitedStock": 0,
  "allowNegativeStock": 0,
  "state": 0,
  "barCode": "885370145717",
  "code": "15",
  "imagestionCenterCost": 0,
  "imagestionAccount": 0,
  "imagestionConceptCod": 0,
  "imagestionProyectCod": 0,
  "imagestionCategoryCod": 0,
  "imagestionProductId": 0,
  "serialNumber": 0,
  "prestashopCombinationId": 0,
  "prestashopValueId": 0,
  "product": {
    "href": "https://api.bsale.cl/v1/products/2308.json",
    "id": "2308"
  },
  "attribute_values": {
    "href": "https://api.bsale.cl/v1/variants/5730/attribute_values.json"
  }
}
```
- **href**, url de la variante (String).
- **id**, identificador único de la variante (Integer).
- **description**, nombre de la variante (String).
- **unlimitedStock**, indica si la variante posee stock ilimitado No(0) o Si (1) (Boolean).
- **allowNegativeStock**, indica si la variante permite stock negativo No(0) o Si (1) (Boolean).
- **state**, estado de la variante activo(0) o inactivo (1) (Boolean).
- **barCode**, código de barras de la variante (String) .
- **code**, SKU de la variante (String) .
- **imagestionCenterCost**, centro de costo imagestion (String).
- **imagestionAccount**, cuenta imagestion (String).
- **imagestionConceptCod**, concepto imagestion (String).
- **imagestionProyectCod**, proyecto imagestion (String).
- **imagestionCategoryCod**, categoría imagestion (Integer).
- **imagestionProductId**, producto imagestion (Integer).
- **serialNumber**, numero de serie del producto (Integer).
- **prestashopCombinationId**, identificador en prestashop (Integer).
- **prestashopValueId**, identificador en prestashop (Integer).
- **product**, nodo que indica la relación con el producto.
- **attribute_values**, nodo que indica los valores de los atributos del tipo de producto.

## GET lista de variantes

* `GET /v1/variants.json` retornara todas las variantes.

####Parametros

- *limit*, limita la cantidad de items de una respuesta JSON, si no se envía el limit es 25.
- *offset*, permite paginar los items de una respuesta JSON, si no se envía el offset es 0.
- *fields*, solo devolver atributos específicos de un recurso
- *expand*, permite expandir instancias y colecciones.
- *description*, Permite filtrar por nombre de la variante.
- *barcode*, filtra por código de barra del producto.
- *code*, filtra por código del producto.
- *serialnumber*, filtra los clientes por email.
- *productid*, recupera los clientes con forma de pago.
- *state*, boolean (0 o 1) indica si los clientes están activos(0) inactivos (1).

####Ejemplos

* `GET /v1/variants.json?limit=10&offset=0`
* `GET /v1/variants.json?fields=[description,barCode,code]`
* `GET /v1/variants.json?state=0`
* `GET /v1/variants.json?productid=26`
* `GET /v1/variants.json?expand=[product]`

####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/variants.json",
  "count": 4591,
  "limit": 25,
  "offset": 0,
  "items": [
    {
      "href": "https://api.bsale.cl/v1/variants/5730.json",
      "id": 5730,
      "description": "360",
      "unlimitedStock": 0,
      "allowNegativeStock": 0,
      "state": 0,
      "barCode": "885370145717",
      "code": "15",
      "imagestionCenterCost": 0,
      "imagestionAccount": 0,
      "imagestionConceptCod": 0,
      "imagestionProyectCod": 0,
      "imagestionCategoryCod": 0,
      "imagestionProductId": 0,
      "serialNumber": 0,
      "prestashopCombinationId": 0,
      "prestashopValueId": 0,
      "product": {
        "href": "https://api.bsale.cl/v1/products/2308.json",
        "id": "2308"
      },
      "attribute_values": {
        "href": "https://api.bsale.cl/v1/variants/5730/attribute_values.json"
      }
    },
    {
      "href": "https://api.bsale.cl/v1/variants/5731.json",
      "id": 5731,
      "description": "360",
      "unlimitedStock": 0,
      "allowNegativeStock": 0,
      "state": 0,
      "barCode": "885370202908",
      "code": "16",
      "imagestionCenterCost": 0,
      "imagestionAccount": 0,
      "imagestionConceptCod": 0,
      "imagestionProyectCod": 0,
      "imagestionCategoryCod": 0,
      "imagestionProductId": 0,
      "serialNumber": 0,
      "prestashopCombinationId": 0,
      "prestashopValueId": 0,
      "product": {
        "href": "https://api.bsale.cl/v1/products/2309.json",
        "id": "2309"
      },
      "attribute_values": {
        "href": "https://api.bsale.cl/v1/variants/5731/attribute_values.json"
      }
    },
    {
      "href": "https://api.bsale.cl/v1/variants/5732.json",
      "id": 5732,
      "description": "360",
      "unlimitedStock": 0,
      "allowNegativeStock": 0,
      "state": 0,
      "barCode": "885370114850",
      "code": "17",
      "imagestionCenterCost": 0,
      "imagestionAccount": 0,
      "imagestionConceptCod": 0,
      "imagestionProyectCod": 0,
      "imagestionCategoryCod": 0,
      "imagestionProductId": 0,
      "serialNumber": 0,
      "prestashopCombinationId": 0,
      "prestashopValueId": 0,
      "product": {
        "href": "https://api.bsale.cl/v1/products/2310.json",
        "id": "2310"
      },
      "attribute_values": {
        "href": "https://api.bsale.cl/v1/variants/5732/attribute_values.json"
      }
    },
    {
      "href": "https://api.bsale.cl/v1/variants/5733.json",
      "id": 5733,
      "description": "360",
      "unlimitedStock": 0,
      "allowNegativeStock": 0,
      "state": 0,
      "barCode": "885370117806",
      "code": "32",
      "imagestionCenterCost": 0,
      "imagestionAccount": 0,
      "imagestionConceptCod": 0,
      "imagestionProyectCod": 0,
      "imagestionCategoryCod": 0,
      "imagestionProductId": 0,
      "serialNumber": 0,
      "prestashopCombinationId": 0,
      "prestashopValueId": 0,
      "product": {
        "href": "https://api.bsale.cl/v1/products/2311.json",
        "id": "2311"
      },
      "attribute_values": {
        "href": "https://api.bsale.cl/v1/variants/5733/attribute_values.json"
      }
    }
  ]
}
```
## GET una variante

* `GET /v1/variants/5730.json` retornara una variante específica.

####Parametros

- *expand*, permite expandir instancias y colecciones.

####Ejemplos

* `GET /v1/variants/5730.json?expand=[product]`

####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/variants/5730.json",
  "id": 5730,
  "description": "360",
  "unlimitedStock": 0,
  "allowNegativeStock": 0,
  "state": 0,
  "barCode": "885370145717",
  "code": "15",
  "imagestionCenterCost": 0,
  "imagestionAccount": 0,
  "imagestionConceptCod": 0,
  "imagestionProyectCod": 0,
  "imagestionCategoryCod": 0,
  "imagestionProductId": 0,
  "serialNumber": 0,
  "prestashopCombinationId": 0,
  "prestashopValueId": 0,
  "product": {
    "href": "https://api.bsale.cl/v1/products/2308.json",
    "id": "2308"
  },
  "attribute_values": {
    "href": "https://api.bsale.cl/v1/variants/5730/attribute_values.json"
  }
}
```
## GET Cantidad de variantes

* `GET /v1/variants/count.json`
```json
{
  "count": 165
}
```
## GET valores de atributos de una variante

* `GET /v1/variants/5730/attribute_values.json`
```json
{
  "href": "https://api.bsale.cl/v1/variants/5730/attribute_values.json",
  "count": 4,
  "limit": 25,
  "offset": 0,
  "items": [
    {
      "href": "https://api.bsale.cl/v1/variants/5730/attribute_values/34192.json",
      "id": 34192,
      "description": "Microsoft",
      "attribute": {
        "href": "https://api.bsale.cl/v1/product_types/6/attributes/25.json",
        "id": "25"
      }
    },
    {
      "href": "https://api.bsale.cl/v1/variants/5730/attribute_values/34193.json",
      "id": 34193,
      "description": "14-09-2010",
      "attribute": {
        "href": "https://api.bsale.cl/v1/product_types/6/attributes/28.json",
        "id": "28"
      }
    },
    {
      "href": "https://api.bsale.cl/v1/variants/5730/attribute_values/34194.json",
      "id": 34194,
      "description": "370",
      "attribute": {
        "href": "https://api.bsale.cl/v1/product_types/6/attributes/29.json",
        "id": "29"
      }
    },
    {
      "href": "https://api.bsale.cl/v1/variants/5730/attribute_values/34195.json",
      "id": 34195,
      "description": "360",
      "attribute": {
        "href": "https://api.bsale.cl/v1/product_types/6/attributes/24.json",
        "id": "24"
      }
    }
  ]
}
```
## POST una variante

* `POST /v1/variants.json`

Se debe enviar un Json con la siguiente estructura.
```json
{
  "productId": 595,
  "description": "Nintendo Wii U Pro Controller"
}
```
#### Valor de los atributos
Si el tipo de producto al que pertenece la variante posee atributos, se deben enviar los valores que eston van a tener, junto con
el "id" del atributo.
```json
"attribute_values": [
  {
    "description": "Nintendo",
    "attributeId": 46
  },
  {
    "description": "Wii U",
    "attributeId": 47
  }
]
```
- **description**, Valor del atributo (String).
- **attributeId**, identificador unico del [atributo] esto viene del tipo de producto (Integer).
[atributo]:https://github.com/gmontero/API-Bsale/wiki/Tipos-de-producto#get-atributos-de-un-tipo-de-producto

#### Ejemplo de estructura JSON
```json
{
  "productId": 595,
  "description": "Nintendo Wii U Pro Controller",
  "attribute_values": [
    {
      "description": "Nintendo",
      "attributeId": 46
    },
    {
      "description": "Wii U",
      "attributeId": 47
    }
  ]
}
```
####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/variants/2110.json",
  "id": 2110,
  "description": "Nintendo Wii U Pro Controller",
  "unlimitedStock": 0,
  "allowNegativeStock": 0,
  "state": 0,
  "barCode": 1415381671,
  "code": 1415381671,
  "imagestionCenterCost": 0,
  "imagestionAccount": 0,
  "imagestionConceptCod": 0,
  "imagestionProyectCod": 0,
  "imagestionCategoryCod": 0,
  "imagestionProductId": 0,
  "serialNumber": 0,
  "prestashopCombinationId": 0,
  "prestashopValueId": 0,
  "product": {
    "href": "https://api.bsale.cl/v1/products/595.json",
    "id": "595"
  },
  "attribute_values": {
    "href": "https://api.bsale.cl/v1/variants/2110/attribute_values.json"
  }
}
```
## PUT una variante

* `PUT /v1/variants/2110.json`

Se debe enviar un Json con la siguiente estructura.
```json
{
  "id": 2110,
  "productId": 595,
  "description": "Nintendo Wii U Basic Controller",
  "attribute_values": [
    {
      "description": "Nintendo",
      "attributeId": 46
    },
    {
      "description": "Wii U",
      "attributeId": 47
    }
  ]
}
```

####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/variants/2110.json",
  "id": 2110,
  "description": "Nintendo Wii U Basic Controller",
  "unlimitedStock": 0,
  "allowNegativeStock": 0,
  "state": 0,
  "barCode": 1415381671,
  "code": 1415381671,
  "imagestionCenterCost": 0,
  "imagestionAccount": 0,
  "imagestionConceptCod": 0,
  "imagestionProyectCod": 0,
  "imagestionCategoryCod": 0,
  "imagestionProductId": 0,
  "serialNumber": 0,
  "prestashopCombinationId": 0,
  "prestashopValueId": 0,
  "product": {
    "href": "https://api.bsale.cl/v1/products/595.json",
    "id": "595"
  },
  "attribute_values": {
    "href": "https://api.bsale.cl/v1/variants/2110/attribute_values.json"
  }
}
```
## DELETE una variante virtualmente

* `DELETE /v1/variants/2110.json` cambia el estado de la variante.
```json
{
  "href": "https://api.bsale.cl/v1/variants/2110.json",
  "id": 2110,
  "description": "Nintendo Wii U Basic Controller",
  "unlimitedStock": 0,
  "allowNegativeStock": 0,
  "state": 1,
  "barCode": 1415381671,
  "code": 1415381671,
  "imagestionCenterCost": 0,
  "imagestionAccount": 0,
  "imagestionConceptCod": 0,
  "imagestionProyectCod": 0,
  "imagestionCategoryCod": 0,
  "imagestionProductId": 0,
  "serialNumber": 0,
  "prestashopCombinationId": 0,
  "prestashopValueId": 0,
  "product": {
    "href": "https://api.bsale.cl/v1/products/595.json",
    "id": "595"
  },
  "attribute_values": {
    "href": "https://api.bsale.cl/v1/variants/2110/attribute_values.json"
  }
}
```