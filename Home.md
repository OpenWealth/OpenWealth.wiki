
![openwealthLogo_wide](https://github.com/user-attachments/assets/637bb9ab-2aa2-4a9b-ab1f-2c58f3031717)


# Introduction

Welcome to the OpenWealth GitHub wiki, the documentation hub for the OpenWealth API standards and related specifications. We are building a secure, interoperable, and open standard for wealth management APIs, enabling seamless integration between banks, portfolio managers, fintechs, and clients.

This is where the OpenWealth community collaborates on 3 APIs:

- [Customer API](customer-api) - focus on customer life cycle managment, such as onboarding a new client, providing KYC information to the bank etc.
- [Custody API](custody-api) - focus on securities accounting including post-trade transaction data and position valuation
- [Trading API](trading-api) - focus on order placement and related processes for authorized accounts

This Wiki is split down into detailed documentation of each of the APIs, including use cases, underlying entity model, samples etc. It also contains a guide for implementors and consumers of these APIs: guidelines, good practices, examples, code generation and shared knowledge.

# Getting Started

There are many ways to work with an OpenAPI specification (OAS). The OPENAPI Initiative provides a great tutorial on how to read and understand a specification file:

[OpenAPI Initiative tutorial](https://learn.openapis.org/)

There are a number of tools that help visualize the content of an API. A frequently used UI and editor is provided by Swagger:

[Swagger Editor](https://editor-next.swagger.io/)

More details on how to work with the our APIs you find in our wiki on this page:

[Getting started](getting-started)

# An exemplary user journey connecting all OpenWealth APIs

A practical example on how to use these APIs would be the following user journey:

An EAM (external asset manager) would connect his PMS (portfolio management system), where he would manage his customer data (CRM) as well as the portfolios associated to the particular customer. Through the PMS he would use the 'Customer API' to open a new client at his custodian of choice, provide KYC data and trigger the account opening for a new safekeeping account. After a successful opening and the initial fund flows into the account, the PMS would use the 'Custody API' to fetch data related to the available funds in the newly created account. Through the 'Trading API' the PMS would send investment decisions by the EAM to the bank (i.e. purchase of stock etc.). After a successful execution, the details of the trade - bookings, fees, taxes etc. - again would be available through the 'Custody API'.
