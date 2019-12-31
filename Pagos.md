![https://apidoc.bsalelab.com/](https://i.imgur.com/L54YXTi.png)
[**### Clic aquí para ir!**](https://apichile.bsalelab.com/)

## Estructura JSON

Al realizar una petición HTTP, el servicio retornara un JSON con la siguiente estructura:
```json
{
  "href": "https://api.bsale.cl/v1/payments/81920.json",
  "id": 81920,
  "recordDate": "",
  "amount": 63027.0,
  "operationNumber": null,
  "accountingDate": "",
  "checkDate": null,
  "checkNumber": null,
  "checkAmount": null,
  "checkTaken": 0,
  "isCreditPayment":0,
  "createdAt": 1503948833,
  "state": 0,
  "payment_type": {
    "href": "https://api.bsale.cl/v1/payment_types/1.json",
    "id": "1"
  },
  "office": {
    "href": "https://api.bsale.cl/v1/offices/2.json",
    "id": "2"
  },
  "user": {
    "href": "https://api.bsale.cl/v1/users/34.json",
    "id": "34"
  },
  "document": {
    "href": "https://api.bsale.cl/v1/documents/195.json",
    "id": "195"
  }
}

```
- **href**, url de un pago (String).
- **id**, identificador único del pago (Integer).
- **recordDate**, fecha en que se realizo el pago (Integer).
- **amount**, monto del pago (Float).
- **checkDate**, fecha del cheque (Integer).
- **checkNumber**, numero del cheque (Integer).
- **checkAmount**, monto del cheque (Float).
- **checkTaken**, indica si el cheque con que se realizo el pago fue cobrado (Boolean).
- **isCreditPayment**, indica si el pago es realizado a un crédito adeudado (0 o 1).
- **createdAt**, fecha de cuando fue creado el pago (Integer).
- **state**, boolean (0 o 1) indica si el pago esta activos(0) inactivos(1).
- **payment_type**, nodo que indica la forma de pago en la cual se realizo el pago.
- **document**, nodo que indica a que documento se le realizo el pago.
- **documents**, arreglo que indica a que documentos se realizó el pago de un crédito adeudado (solo cuando isCreditPayment = 1).
- **office**, nodo que indica la sucursal donde se realizo el pago.
- **user**, nodo que indica el usuario que realizo el pago.

## GET lista de pagos

* `GET /v1/payments.json` retornara todos los pagos realizados.

#### Parametros

- *limit*, limita la cantidad de items de una respuesta JSON, por defecto el limit es 25, el máximo permitido es 50.
- *offset*, permite paginar los items de una respuesta JSON, por defecto el offset es 0.
- *fields*, solo devolver atributos específicos de un recurso
- *expand*, permite expandir instancias y colecciones.
- *recorddate*, Permite filtrar por fecha del pago.
- *documentid*, Permite filtrar por el id del documento.
- *number*, filtra documentos por el folio.
- *codesii*, filtra documentos por el código tributario.
- *state*, boolean (0 o 1) indica si los pagos están activos(0) inactivos(1).

#### Ejemplos

* `GET /v1/payments.json?limit=10&offset=0`
* `GET /v1/payments.json?recorddate=1393642800,`
* `GET /v1/payments.json?documentid=856,`
* `GET /v1/payments.json?codesii=33&number=10,`
* `GET /v1/payments.json?expand=[office,payment_type]`

#### Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/payments.json",
  "count": 155881,
  "limit": 3,
  "offset": 0,
  "items": [
      {
      "href": "https://api.bsale.cl/v1/payments/79.json",
      "id": 79,
      "recordDate": 1548720000,
      "amount": 6000,
      "operationNumber": null,
      "accountingDate": "",
      "checkDate": null,
      "checkNumber": null,
      "checkAmount": null,
      "checkTaken": 0,
      "isCreditPayment": 0,
      "createdAt": 1548768524,
      "state": 0,
      "payment_type": {
          "href": "https://api.bsale.cl/v1/payment_types/4.json",
          "id": "4"
      },
      "document": {
          "href": "https://api.bsale.cl/v1/documents/195.json",
          "id": "195"
      },
      "office": {
          "href": "https://api.bsale.cl/v1/offices/1.json",
          "id": "1"
      },
      "user": {
          "href": "https://api.bsale.cl/v1/users/1.json",
          "id": "1"
      }
    },
    {
      "href": "https://api.bsale.cl/v1/payments/78.json",
      "id": 78,
      "recordDate": 1548720000,
      "amount": 29142,
      "operationNumber": null,
      "accountingDate": "",
      "checkDate": null,
      "checkNumber": null,
      "checkAmount": null,
      "checkTaken": 0,
      "isCreditPayment": 1,
      "createdAt": 1548768418,
      "state": 0,
      "payment_type": {
          "href": "https://api.bsale.cl/v1/payment_types/4.json",
          "id": "4"
      },
      "documents": [
          {
              "href": "https://api.bsale.cl/v1/documents/194.json",
              "id": "194",
              "amount": 2002
          },
          {
              "href": "https://api.bsale.cl/v1/documents/195.json",
              "id": "195",
              "amount": 6000
          },
          {
              "href": "https://api.bsale.cl/v1/documents/196.json",
              "id": "196",
              "amount": 21140
          }
      ],
      "office": {
          "href": "https://api.bsale.cl/v1/offices/1.json",
          "id": "1"
      },
      "user": {
          "href": "https://api.bsale.cl/v1/users/1.json",
          "id": "1"
      }
    }
  ],
  "next": "https://api.bsale.cl/v1/payments.json?limit=3\u0026offset=3"
}
```
## GET un pago

* `GET /v1/payments/950.json` retornara un pago específico.

#### Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/payments/950.json",
  "id": 950,
  "recordDate": 1396494000,
  "amount": "68643.0",
  "checkDate": null,
  "checkNumber": null,
  "checkAmount": "0",
  "state": 0,
  "payment_type": {
    "href": "https://api.bsale.cl/v1/payment_types/1.json",
    "id": "1"
  },
  "document": {
    "href": "https://api.bsale.cl/v1/documents/3285.json",
    "id": "3285"
  },
  "office": {
    "href": "https://api.bsale.cl/v1/offices/2.json",
    "id": "2"
  },
  "user": {
    "href": "https://api.bsale.cl/v1/users/7.json",
    "id": "7"
  }
}
```
## GET pagos agrupados por forma de pago

* `GET /v1/payments/group_payment_types.json` retornara todos los pagos realizados.

#### Parametros

- *limit*, limita la cantidad de items de una respuesta JSON, si no se envía el limit es 25.
- *offset*, permite paginar los items de una respuesta JSON, si no se envía el offset es 0.
- *fields*, solo devolver atributos específicos de un recurso
- *expand*, permite expandir instancias y colecciones.
- *recorddate*, Permite filtrar por fecha del pago.
- *codesii*, Código documento basado en los identificadores del SII, pueden ser varios separados por coma.
- *documentid*, filtra por documento.
- *officeid*, filtra por sucursal.
- *paymenttypeid*, filtra por forma de pago.

#### Ejemplos

* `GET /v1/payments/group_payment_types.json?limit=10&offset=0`
* `GET /v1/payments/group_payment_types.json?recorddate=1393642800,`

#### Respuesta
```json
[
  {
    "recordDate": 1396494000,
    "paymentTypeTotalAmount": 40906.0,
    "paymentTypeId": 1,
    "paymentTypeName": "Efectivo",
    "paymentLedgerAccount": null,
    "isCheck": 0,
    "isCreditNote": 0,
    "isClientCredit": 0,
    "isCash": 1,
    "isCreditMemo": 0,
    "codesii": "35",
    "officeId": 1,
    "officeName": "Puerto Varas",
    "officeCostCenter": "",
    "details": [

    ]
  },
  {
    "recordDate": 1396494000,
    "paymentTypeTotalAmount": 174592.0,
    "paymentTypeId": 1,
    "paymentTypeName": "Efectivo",
    "paymentLedgerAccount": null,
    "isCheck": 0,
    "isCreditNote": 0,
    "isClientCredit": 0,
    "isCash": 1,
    "isCreditMemo": 0,
    "codesii": "39",
    "officeId": 2,
    "officeName": "Los Angeles",
    "officeCostCenter": "",
    "details": [

    ]
  },
  {
    "recordDate": 1396494000,
    "paymentTypeTotalAmount": 75204.0,
    "paymentTypeId": 2,
    "paymentTypeName": "Tarjeta de Crédito",
    "paymentLedgerAccount": null,
    "isCheck": 0,
    "isCreditNote": 0,
    "isClientCredit": 0,
    "isCash": 0,
    "isCreditMemo": 0,
    "codesii": "35",
    "officeId": 1,
    "officeName": "Puerto Varas",
    "officeCostCenter": "",
    "details": [
      {
        "name": "Nº Comprobante",
        "value": ""
      }
    ]
  },
  {
    "recordDate": 1396494000,
    "paymentTypeTotalAmount": 54328.0,
    "paymentTypeId": 2,
    "paymentTypeName": "Tarjeta de Crédito",
    "paymentLedgerAccount": null,
    "isCheck": 0,
    "isCreditNote": 0,
    "isClientCredit": 0,
    "isCash": 0,
    "isCreditMemo": 0,
    "codesii": "39",
    "officeId": 2,
    "officeName": "Los Angeles",
    "officeCostCenter": "",
    "details": [
      {
        "name": "Nº Comprobante",
        "value": ""
      }
    ]
  },
  {
    "recordDate": 1396494000,
    "paymentTypeTotalAmount": 816873.0,
    "paymentTypeId": 4,
    "paymentTypeName": "Crédito",
    "paymentLedgerAccount": "",
    "isCheck": 0,
    "isCreditNote": 0,
    "isClientCredit": 1,
    "isCash": 0,
    "isCreditMemo": 0,
    "codesii": "33",
    "officeId": 1,
    "officeName": "Puerto Varas",
    "officeCostCenter": "",
    "details": [

    ]
  },
  {
    "recordDate": 1396494000,
    "paymentTypeTotalAmount": 16373.0,
    "paymentTypeId": 5,
    "paymentTypeName": "Cheque",
    "paymentLedgerAccount": "",
    "isCheck": 1,
    "isCreditNote": 0,
    "isClientCredit": 0,
    "isCash": 0,
    "isCreditMemo": 0,
    "codesii": "39",
    "officeId": 2,
    "officeName": "Los Angeles",
    "officeCostCenter": "",
    "details": [
      {
        "name": "Banco",
        "value": ""
      },
      {
        "name": "Número",
        "value": ""
      }
    ]
  },
  {
    "recordDate": 1396494000,
    "paymentTypeTotalAmount": 32658.0,
    "paymentTypeId": 6,
    "paymentTypeName": "Tarjeta de Débito",
    "paymentLedgerAccount": "",
    "isCheck": 0,
    "isCreditNote": 0,
    "isClientCredit": 0,
    "isCash": 0,
    "isCreditMemo": 0,
    "codesii": "39",
    "officeId": 2,
    "officeName": "Los Angeles",
    "officeCostCenter": "",
    "details": [
      {
        "name": "N Operacion",
        "value": ""
      }
    ]
  }
]
```
## GET cantidad de pagos

* `GET /v1/payments/count.json`

#### Parametros

- *state*, permite filtrar por estado, activos (0) inactivos (1).

#### Respuesta
```json
{
  "count": 1926
}
```
## POST un Pago

* `POST /v1/payments.json`

Se debe enviar un Json con la siguiente estructura.
```json
{
  "recordDate": 1436214454,
  "amount": 3791,
  "documentId": 3004,
  "paymentTypeId": 11
}
```
#### Atributos dinámicos (opcional)
En el caso de necesitar agregar atributos adicionales al pago, se necesita agregar un nodo similar a:
```json
"dynamicAttributes": [
  {
    "description": "comprobante 123456",
    "dynamicAttributeId": 1
  }
]
```
#### Respuesta
```json
{
  "href": "https://api.bsale.cl/v1/payments/4873.json",
  "id": 4873,
  "recordDate": 1436214454,
  "amount": 3791,
  "checkDate": null,
  "checkNumber": null,
  "checkAmount": null,
  "checkTaken": 0,
  "state": 0,
  "payment_type": {
    "href": "https://api.bsale.cl/v1/payment_types/11.json",
    "id": "11"
  },
  "document": {
    "href": "https://api.bsale.cl/v1/documents/3004.json",
    "id": "3004"
  },
  "office": {
    "href": "https://api.bsale.cl/v1/offices/2.json",
    "id": "2"
  },
  "user": {
    "href": "https://api.bsale.cl/v1/users/2.json",
    "id": "2"
  }
}
```
