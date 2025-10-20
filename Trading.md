# Trading API - Standardised Order & Trade Lifecycle

The **Trading API** (previously *Order Placement API*) is the REST-based API defined by the
**OpenWealth Association** that enables wealth-management participants - portfolio-management systems,
robo-advisors, custodians, and brokers - to support the order lifecycle with a standard API.

Open the spec in Swagger here: <a href="https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/OpenWealth/OpenWealth/refs/heads/main/tradingAPI.yaml" target="_blank">Trading API</a>

With the API you can

- Discover entitled customers and accounts
- Obtain executable prices
- Place & manage orders
- Track status and execution
- Subscribe to push events

## Business objects and data entities

The main business objects in this API are

* Customer
* Account
* Financial Instrument
* Order, Allocation and Legs
* Quote

How OpenWealth understands these entities and what the relationship between them is, is described in detail here:

[Business objects and data entities](trading-data-model)


more to follow