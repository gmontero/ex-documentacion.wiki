## Estructura JSON

Al realizar una petición HTTP, el servicio retornara un JSON con la siguiente estructura:
```json
{
  "href": "https://api.bsale.cl/v1/clients/80.json",
  "id": 80,
  "firstName": "juanito",
  "lastName": "mena",
  "code": "",
  "phone": "",
  "company": "juanito mena",
  "note": null,
  "facebook": null,
  "twitter": "",
  "hasCredit": 1,
  "maxCredit": "10000.0",
  "state": 0,
  "activity": "Sin Giro",
  "city": "",
  "municipality": "",
  "address": "",
  "companyOrPerson": 0,
  "sendDte": 0,
  "prestashopClienId": 0,
  "contacts": {
    "href": "https://api.bsale.cl/v1/clients/80/contacts.json"
  }
}
```
- **href**, url del cliente (String).
- **id**, identificador único del cliente (Integer).
- **firstName**, nombre del cliente (String).
- **lastName**, apellido del cliente (String).
- **code**, rut del cliente (String).
- **phone**, teléfono del cliente (String).
- **company**, empresa del cliente (String).
- **note**, una descripción del cliente (String).
- **facebook**, facebook del cliente (String).
- **twitter**, twitter del cliente.
- **hasCredit**, indica si el cliente posee crédito No(0) o Si(1) (Boolean).
- **maxCredit**, monto máximo de crédito del cliente (Float).
- **state**, estado del cliente indica si esta activo(0) o inactivo (1) (Boolean).
- **activity**, giro del cliente (String).
- **city**, ciudad del cliente (String).
- **municipality**, comuna del cliente (String).
- **companyOrPerson**, indica si el cliente es persona o empresa No(0) o Si(1) (Boolean).
- **sendDte**, indica si al cliente se le envía el XML del DTE No(0) o Si(1) (Boolean).
- **prestashopClienId**, identificador en prestashop (String).
- **contacts**, nodo que indica la relación con los contactos del cliente.

## GET lista de clientes

* `GET /v1/clients.json` retornara todos los clientes.

####Parametros

- *limit*, limita la cantidad de items de una respuesta JSON, si no se envía el limit es 25.
- *offset*, permite paginar los items de una respuesta JSON, si no se envía el offset es 0.
- *fields*, solo devolver atributos específicos de un recurso
- *expand*, permite expandir instancias y colecciones.
- *code*, Permite filtrar por rut del cliente.
- *firstname*, filtra los clientes por nombre.
- *lastname*, filtra los clientes por apellido.
- *email*, filtra los clientes por email.
- *paymenttypeid*, recupera los clientes con forma de pago.
- *salesconditionid*, recupera los clientes por la condición de venta.
- *state*, boolean (0 o 1) indica si los clientes están activos(0) inactivos (1).

####Ejemplos

* `GET /v1/clients.json?limit=10&offset=0`
* `GET /v1/clients.json?fields=[firstname,lastname]`
* `GET /v1/clients.json?code=1-9`
* `GET /v1/clients.json?paymenttypeid=1`
* `GET /v1/clients.json?expand=[contacts,payment_type]`

####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/clients.json",
  "count": 112,
  "limit": 25,
  "offset": 0,
  "items": [
    {
      "href": "https://api.bsale.cl/v1/clients/65.json",
      "id": 65,
      "firstName": "a",
      "lastName": "sa",
      "code": "92.341.000-7",
      "phone": "",
      "company": "a sa",
      "note": "",
      "facebook": "",
      "twitter": "",
      "hasCredit": 1,
      "maxCredit": "10000.0",
      "state": 1,
      "activity": "Sin Giro",
      "city": "",
      "municipality": "",
      "address": "",
      "companyOrPerson": 0,
      "sendDte": 0,
      "prestashopClienId": 0,
      "contacts": {
        "href": "https://api.bsale.cl/v1/clients/65/contacts.json"
      }
    },
    {
      "href": "https://api.bsale.cl/v1/clients/102.json",
      "id": 102,
      "firstName": "Adriana",
      "lastName": "Talhouk",
      "code": "",
      "phone": "",
      "company": "Adriana Talhouk",
      "note": null,
      "facebook": null,
      "twitter": "",
      "hasCredit": 1,
      "maxCredit": "10000.0",
      "state": 0,
      "activity": "Sin Giro",
      "city": "",
      "municipality": "",
      "address": "",
      "companyOrPerson": 0,
      "sendDte": 0,
      "prestashopClienId": 0,
      "contacts": {
        "href": "https://api.bsale.cl/v1/clients/102/contacts.json"
      }
    }
  ]
}
```
## GET único cliente

* `GET /v1/clients/55.json` retornara un cliente específico.

####Parametros

- *expand*, permite expandir instancias y colecciones.

####Ejemplos

* `GET /v1/clients/55.json?expand=[contacts,payment_type]`

####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/clients/80.json",
  "id": 80,
  "firstName": "juanito",
  "lastName": "mena",
  "code": "",
  "phone": "",
  "company": "juanito mena",
  "note": null,
  "facebook": null,
  "twitter": "",
  "hasCredit": 1,
  "maxCredit": "10000.0",
  "state": 0,
  "activity": "Sin Giro",
  "city": "",
  "municipality": "",
  "address": "",
  "companyOrPerson": 0,
  "sendDte": 0,
  "prestashopClienId": 0,
  "contacts": {
    "href": "https://api.bsale.cl/v1/clients/80/contacts.json"
  }
}
```
## GET lista de contactos de un cliente

* `GET /v1/clientes/55/contacts.json`
```json
{
  "href": "https://api.bsale.cl/v1/clients/4/contacts.json",
  "count": 2,
  "limit": 25,
  "offset": 0,
  "items": [
    {
      "href": "https://api.bsale.cl/v1/clients/4/contacts/31.json",
      "id": 31,
      "firstName": "Andres",
      "lastName": "Villanueva",
      "phone": "2220936",
      "email": "a.villanueva@gmail.cl"
    },
    {
      "href": "https://api.bsale.cl/v1/clients/4/contacts/32.json",
      "id": 32,
      "firstName": "Juana ",
      "lastName": "Jeldres",
      "phone": "2220928",
      "email": "recepcion@gmail.cl"
    }
  ]
}
```
## GET un único contacto de un cliente

* `GET /v1/clientes/4/contacts/31.json`
```json
{
  "href": "https://api.bsale.cl/v1/clients/4/contacts/31.json",
  "id": 31,
  "firstName": "Andres",
  "lastName": "Villanueva",
  "phone": "2220936",
  "email": "a.villanueva@gmail.cl"
}
```
## GET cantidad de clientes

* `GET /v1/clients/count.json`
```json
{
  "count": 66
}
```
## GET documentos pendientes de pago

* `GET /v1/clients/outstanding_documents.json`

####Parametros

- *clientid*, Permite filtrar por id del cliente.
- *code*, Permite filtrar por rut del cliente.

####Ejemplos

* `GET /v1/clients/outstanding_documents.json?code=7513098-8`
* `GET /v1/clients/outstanding_documents.json?clientid=1`

####Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/clients/1.json",
  "id": 1,
  "firstName": "Pedro",
  "lastName": "Mancilla",
  "code": "7513098-8",
  "email": "pmancilla@gmail.com",
  "phone": "232322",
  "company": "Pedro Mancilla",
  "document": [
    {
      "href": "https://api.bsale.cl/v1/documents/3004.json",
      "id": 3004,
      "name": "Boleta",
      "number": 4534349,
      "emissionDate": 1402372800,
      "expirationDate": 1402372800,
      "totalAmount": 1190,
      "totalAmountOwed": 1190
    },
    {
      "href": "https://api.bsale.cl/v1/documents/3155.json",
      "id": 3155,
      "name": "Factura Electronica",
      "number": 125551,
      "emissionDate": 1406088000,
      "expirationDate": 1406088000,
      "totalAmount": 3791,
      "totalAmountOwed": 3791
    },
    {
      "href": "https://api.bsale.cl/v1/documents/3372.json",
      "id": 3372,
      "name": "Factura Electronica",
      "number": 125582,
      "emissionDate": 1409112000,
      "expirationDate": 1411700400,
      "totalAmount": 3500,
      "totalAmountOwed": 3500
    },
    {
      "href": "https://api.bsale.cl/v1/documents/3623.json",
      "id": 3623,
      "name": "Factura Electronica",
      "number": 125681,
      "emissionDate": 1413342000,
      "expirationDate": 1415934000,
      "totalAmount": 128996,
      "totalAmountOwed": 128996
    }
  ]
}
```

## POST un cliente

* `POST /v1/clients.json`

Se debe enviar un Json con la siguiente estructura.
```json
{
  "facebook": "",
  "municipality": "Las Condes",
  "phone": "66287196",
  "activity": "Venta de ropa",
  "city": "Santiago",
  "maxCredit": 100000,
  "hasCredit": 1,
  "lastName": "Muñoz",
  "note": "Cliente premiun",
  "firstName": "Marcela",
  "company": "Particular",
  "address": "Los trigales 372",
  "email": "mmunoz@.email.cl",
  "twitter": "",
  "code": "2-7"
}
```
####Respuesta
```json
{
  "companyOrPerson": 0,
  "address": "Los trigales 372",
  "lastName": "Muñoz",
  "sendDte": 0,
  "city": "Santiago",
  "state": 0,
  "twitter": "",
  "firstName": "Marcela",
  "id": 67,
  "municipality": "Las Condes",
  "maxCredit": 100000.0,
  "note": "Cliente premiun",
  "phone": "66287196",
  "contacts": {
    "href": "https://api.bsale.cl/v1/clients/67/contacts.json"
  },
  "prestashopClienId": 0,
  "activity": "Venta de ropa",
  "hasCredit": 1,
  "facebook": "",
  "company": "Particular",
  "code": "2-7",
  "href": "https://api.bsale.cl/v1/clients/67.json"
}
```
## PUT un cliente

* `PUT /v1/clients/67.json`

Se debe enviar un Json con la siguiente estructura.
```json
{
  "id": "67",
  "facebook": "",
  "municipality": "Puerto Montt",
  "phone": "66287196",
  "activity": "Venta de ropa",
  "city": "Puerto Montt",
  "maxCredit": 100000,
  "hasCredit": 1,
  "lastName": "Muñoz",
  "note": "Cliente premiun",
  "firstName": "Marcela",
  "company": "Particular",
  "address": "Los trigales 372",
  "email": "mmunoz@.email.cl",
  "twitter": ""
}
```
####Respuesta
```json
{
  "companyOrPerson": 0,
  "address": "Los trigales 372",
  "lastName": "Muñoz",
  "sendDte": 0,
  "city": "Puerto Montt",
  "state": 0,
  "twitter": "",
  "firstName": "Marcela",
  "id": 67,
  "municipality": "Puerto Montt",
  "maxCredit": 100000.0,
  "note": "Cliente premiun",
  "phone": "66287196",
  "contacts": {
    "href": "https://api.bsale.cl/v1/clients/67/contacts.json"
  },
  "prestashopClienId": 0,
  "activity": "Venta de ropa",
  "hasCredit": 1,
  "facebook": "",
  "company": "Particular",
  "code": "2-7",
  "href": "https://api.bsale.cl/v1/clients/67.json"
}
```
## DELETE un cliente

* `DELETE /v1/clients/30.json` cambia el estado del cliente.
```json
{
  "href": "https://api.bsale.cl/v1/clients/30.json",
  "id": 30,
  "firstName": "Andres",
  "lastName": "Vasquez",
  "code": "1-9",
  "phone": "220800",
  "company": "Servicios varios",
  "note": "",
  "facebook": "",
  "twitter": "",
  "hasCredit": 1,
  "maxCredit": "9100",
  "state": 1,
  "activity": "",
  "city": "Puerto Montt",
  "municipality": "Puerto Montt",
  "address": "Avda. Diego Portales 100",
  "companyOrPerson": 1,
  "sendDte": 0,
  "prestashopClienId": 0,
  "payment_type": {
    "href": "https://api.bsale.cl/v1/payment_types/2.json",
    "id": "2"
  },
  "sale_condition": {
    "href": "https://api.bsale.cl/v1/sale_conditions/1.json",
    "id": "2"
  },
  "contacts": {
    "href": "https://api.bsale.cl/v1/clients/30/contacts.json"
  }
}
```