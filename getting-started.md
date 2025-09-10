## How to use the OpenAPI spec

You find the latest version of the API here:

- [CustomerAPI](https://github.com/OpenWealth/OpenWealth/blob/main/customerManagementAPI.yaml)
- [CustodyAPI](https://github.com/OpenWealth/OpenWealth/blob/main/custodyAPI.yaml)
- [TradingAPI](https://github.com/OpenWealth/OpenWealth/blob/main/custodyAPI.yaml)

The easiest way to get an overview on the endpoints and structures of the API is to copy the content into the Swagger Editor:

[Swagger Editor](https://editor-next.swagger.io/)

You can very easily browse the contained API endpoints and the associated payload schemes in the UI

## What is contained in the specs?

The specs covers information about endpoint paths (API URLs), headers and parameters (such as filter params, cursor and pagination related params etc.) that need to be added to the requests and also the data schemes of the returned data.

## How to implement the spec

With the API specification given in the OpenAPI Format (OAS3) it is very easy to create a code skeleton in your preferred language with the open code generators available here:

[OpenAPI Generator](https://openapi-generator.tech/docs/generators)

There are generators that provide the code foundation for both serving data requests as well as reading data according to the given specification.