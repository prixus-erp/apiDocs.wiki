### Endpoint: /prixus/autoservicio/documentos/crear

This endpoint allows for the creation and issuance of invoices in Prixus ERP.

#### Method: POST

#### Request Parameters:

- **Header:**
  - `Authorization`: Access token obtained through authentication.

- **Body:**
### Header

| Field             | Description                                                                           | Example        |
|-------------------|---------------------------------------------------------------------------------------|----------------|
| idContrato        | ID of the contract sent privately to each client                                      | 1              |
| idEmpresa         | ID of the company sent privately to each client                                        | 11111          |
| grudoc            | 10 for electronic invoices and credit notes                                            | 10             |
| coddoc            | 30 for invoices and 60 for credit notes                                                | 30             |
| codsii            | 30 for invoices and 60 for credit notes                                                | 30             |
| fecdoc            | Document date in ISO 8601 format                                                       | "2024-03-26T20:55:00" |
| fecven            | Due date in ISO 8601 format                                                            | "2024-03-26T20:55:00" |
| rutcte            | Client's RUC previously created in the /prixus/ctacte/create endpoint                  | 13464426       |
| tipref1           | Only for credit notes: SII code of the document being referenced                       | 0              |
| docref1           | Only for credit notes: number of the document being referenced                         | "0"            |
| tipref2           | -                                                                                     | 0              |
| docref2           | -                                                                                     | "0"            |
| codmon            | Currency code previously created in the /prixus/monedas/create section "Monedas"      | 1              |
| monpar            | Exchange rate from local currency to the used currency                                | 1              |
| codbod            | Warehouse code previously created in the "bodegas" section endpoint /prixus/bodega/create | 5            |
| codcen            | Business unit code previously created in the "UnidadNegocio" section endpoint /prixus/unidadnegocio/create | 1 |
| flgimp            | "S" if the document will be issued or "N" if only saved for later issuance             | "S"            |
| glosa             | General comment                                                                       | ""             |
| subtotal          | Sum of line totals from the detail                                                     | 350            |
| descuentos        | Sum of line discounts from the detail                                                   | 0              |
| neto              | Subtotal minus discounts                                                               | 350            |
| iva               | VAT or local tax amount                                                                | 0              |
| total             | Total payment in invoice                                                               | 350            |
| codpag            | Payment method code previously created in the "CondicionPago" section endpoint /prixus/condicionpago/create | 0 |
| plapag            | Payment term in days                                                                   | 0              |
| codlis            | Price list code according to ERP                                                       | 1              |
| codloc            | Company branch code according to /prixus/psucursal/read                                | 1              |
| codcon            | -                                                                                     | 1              |
| codsuc            | Customer branch code previously created in /prixus/csucursales/create                  | 1              |
| exento            | Exempt amount of tax                                                                   | 0              |
| codven            | Seller code previously created in /prixus/vendedores/create                           | 1              |
| pattra            | -                                                                                     | ""             |
| ruttra            | -                                                                                     | 0              |
| digtra            | -                                                                                     | ""             |
| dirdes            | Delivery address                                                                      | "MARIA ELENA 370" |
| regdes            | Delivery region                                                                       | "SIN REGION"   |
| ciudes            | Delivery city                                                                         | "SANTIAGO"     |
| comdes            | Delivery commune                                                                      | "SIN COMUNA"   |
| coment            | -                                                                                     | ""             |
| motivo            | Only for credit notes: cancellation reason code                                        | 9999           |
| codana            | Sales analysis code according to ERP, at least must be 1                                | 1              |
| pordescuento      | Global discount percentage                                                             | 0              |
| hordoc            | Document time in ISO 8601 format                                                       | "2024-03-26T20:55:00" |
| poriva            | VAT or local tax percentage                                                            | 0              |
| coditem           | Item code according to ERP, at least must be 1                                          | 0              |

### Detail

| Field             | Description                                                                           | Example        |
|-------------------|---------------------------------------------------------------------------------------|----------------|
| coddoc            | 30 for invoices and 60 for credit notes                                                | 30             |
| grudoc            | 10 for electronic invoices and credit notes                                            | 10             |
| fecdoc            | Document date in ISO 8601 format                                                       | "2024-03-26 08:44:00" |
| numlin            | Line number of the detail                                                              | 1              |
| codfam            | Family code previously saved in /prixus/familia/create                                 | "MCM"          |
| codsub            | Subfamily code previously saved in /prixus/subfamilia/create                           | "BUS"          |
| codart            | Article code previously saved in /prixus/articulo/create                               | "CDCBAR"       |
| codbus            | Prixus internal article code associated with the sold product                          | "MCMBUSCDCBAR" |
| nomart            | Product name and details **this detail appears on the issued invoice                    | "CRUCERO MCM CIUDAD DEL CABO BARCELONA" |
| coduni            | Unit of measure code                                                                   | 5              |
| cantidad          | Sold quantity                                                                         | 1              |
| unialt            | Alternate unit, leave the same as coduni if it doesn't exist                           | 0              |
| canalt            | Alternate quantity, leave the same as cantidad if it doesn't exist                     | 0              |
| preuni            | Net unit price                                                                        | 350            |
| preuniadi         | -                                                                                     | 0              |
| pretot            | Total unit price                                                                      | 350            |
| pretotadi         | -                                                                                     | 0              |
| codbod            | Warehouse code, keep the same as in the header                                          | 5              |
| glolin            | Additional line description or comment **appears on invoice                             | ""             |
| fecent            | Delivery date                                                                         | "1900-01-01 00:00:00" |
| numlinorden       | -                                                                                     | 0              |
| codloc            | Company branch code according to /prixus/psucursal/read                                | 102            |
| loging            | Creating user login                                                                   | "EMEYER@PRIXUS.CL" |
| fecing            | Creation date                                                                         | "2024-03-26 20:55:00" |
| logmod            | Creating user login                                                                   | "EMEYER@PRIXUS.CL" |
| fecmod            | Creation date                                                                         | "2024-03-26 20:55:00" |
| porcdescuento     | Linear discount percentage (different from global)                                      | 0              |
| descuento         | Linear discount amount                                                                 | 0              |
| porcadicional     | -                                                                                     | 0              |
| adicional         | -                                                                                     | 0              |
| codcen            | Business unit code previously created in the "UnidadNegocio" section endpoint /prixus/unidadnegocio/create | 1 |
| codana            | -                                                                                     | 0              |
| saldoGral         | -                                                                                     | 0              |
| stockGral         | -                                                                                     | 0              |
| preunibruto       | Total unit price with taxes                                                            | 374            |
| idlinearef        | -                                                                                     | null           |
| listaprecio       | ERP price list, at least must be 1                                                     | 0              |
| descuentoneto     | Linear discount amount in net                                                           | 0              |
| descuentoglobal   | Prorated global discount amount according to number of lines                           | 0              |


### **Response:**
**Status 200 OK:** The invoice is created and issued successfully.

**Status 400 Bad Request:** The request contains incorrect or invalid data.

**Status 401 Unauthorized:** Missing or incorrect access token in the authorization header.

**Status 500 Internal Server Error: **Server internal error while processing the request.

This endpoint allows for the creation and issuance of invoices in Prixus ERP. A valid access token must be provided in the authorization header to authenticate the request. Detailed header and detail information should be sent in the request body.

Remember to provide correct and valid values for each field according to the provided specification.