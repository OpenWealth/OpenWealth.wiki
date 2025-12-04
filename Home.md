
![openwealthLogo_wide](https://github.com/user-attachments/assets/637bb9ab-2aa2-4a9b-ab1f-2c58f3031717)

The OpenWealth Association’s mission is to connect financial institutions, WealthTechs and other service providers to develop, maintain and distribute the Open API standard for a global wealth management community. Furthermore, the association aims to foster the exchange of expertise among its members and with third parties, as well as to cooperate with organizations of a similar nature.

On this page:
* [OpenWealth APIs](#openwealth-apis)
* [OpenWealth eco system](#openwealth-eco-system)
* [OpenWealth universe](#openwealth-universe)

Quick links:

* [Getting started](getting-started)
* [Repository structure](repository)
* [Contribution](contribution)

## OpenWealth APIs

OpenWealth defines, maintains and publishes 3 APIs:

- **Customer API** - enabling customer life cycle management, such as onboarding a new client, providing KYC information to the bank etc.  
Documentation [here](customer-api) - Open latest release in Swagger <a href="https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/OpenWealth/OpenWealth/refs/heads/main/customerAPI.yaml" target="_blank">here</a>
- **Custody API** - receiving securities accounting including post-trade transaction data and position valuation.  
Documentation [here](custody-api) - Open latest release in Swagger <a href="https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/OpenWealth/OpenWealth/refs/heads/main/custodyAPI.yaml" target="_blank">here</a>
- **Trading API** - managing order placement and related processes for authorized accounts.  
Documentation [here](trading-api) - Open latest release in Swagger <a href="https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/OpenWealth/OpenWealth/refs/heads/main/tradingAPI.yaml" target="_blank">here</a>

The above links point to the latest release in the form of a bundled OAS3 (OpenAPI Specification) file of the according API.

> Note that this file may get out of sync with the source file unto the next release!

## OpenWealth eco system

In the triangular relationship between custodian bank (custodian), the account holder and/or beneficial owner (the BO) and a third party financial service provider (the TPP) OpenWealth APIs define the <b>data contract</b> between the custodian and TPP - the technical terms by which a service provider is enabled and allowed to exchange data with the custodian: Think of a guide on how to build a <b>standardized plug</b> for digital interactions with between custodian banks and service providers.

```mermaid
flowchart TB
    BO((Beneficial<br>Owner)) <-- Banking Relation --> FI((Financial<br>Institution))
    BO <-- Management Mandate --> EAM((Wealth<br>Manager))
    subgraph Data Exchange - OpenWealth
        FI <-- APIs for Data Consumption<br><b>OW Data Contract</b>--> TPP((Third Party<br>Provider))
        FI <-- Framework<br>Agreement --> EAM
        EAM <-- Consent for<br>Data Consumption --> TPP
    end
    linkStyle 2 color:blue,backgound-color:green,font-size:1.2rem;
```

The <b>Financial institution</b> is typically a bank that provides
* Account managment und payment services
* Safekeeping, execution services and access to trading markets
* Over-The-Counter (OTC) contracts and lending services
* Etc

The <b>Wealth Manager</b> should be understood as an external asset manager (EAM) who is providing wealth management services such as wealth advisory advisory or management to the BO. In the segment of UHNWI this could also be a (multi-) family office providing a set of services.

The <b>Third Party Provide - TPP</b> may be
* a service platform providing applicatory services such as portfolio management systems, wealth data aggregation, analysis & reporting etc.
* a party providing execution and payment services on behalf of the BO or as part of the wealth management mandate

The OpenWealth Association provides
* Definition, maintenance and publication of the API specifications (the actual data contracts) for the scope of the OpenWealth universe
* Documentation of the specification and guides and best practices for implementors - API providers and consumers
* Sample data for a large set of use-cases
* A sandbox environment for implementors to test and develop against
* Q&As and support services for implementors and interested parties

The OpenWealth Association <b>does not</b> provide
* Infrastructure for hosting APIs
* Software/Frameworks for the integration and implementation with software of choice

## OpenWealth universe
### Data objects, relations and context of APIs

The 3 APIs in scope - customer, custody and trading - serve and specify their isolated use-cases. The APIs can be implemented independent of one-another - providing a custody API does not imply the necessity of implementing the customer API etc.. However the APIs and the contained business object (data entities) have partly common, and API overarching significance. It is therefore of great benefit to provide consistency in terms of entity identification and core system data transformation in order to reduce confusion and implementation errors for the API consuming parties. The following graphic illustrates the main entities in scope:

```mermaid
mindmap
  root((OpenWealth<br/>APIs))
    Custody API
        id(Customer)
            id(Positions)
                id(Account)
                id(Instrument)
            id(Transactions)
                id(Movements)
                    id(Account)
                    id(Instrument)
    Trading API
        id(Orders)
            id(Instrument)
            id(Allocations)
                id(Accounts)
            id(Executions)
        id(Quotes)
            id(Instrument)
            id(Customer)
    Customer API
        id(Customer)
            id(Mandates)
                id(Accounts)
                id(Persons)
            id(Persons)
                id(WealthProfile)
                id(RiskProfile)
                id(Job)
                id(Education)

```

A practical example on how to use and connect the OpenWealth APIs would be the following user journey:

An EAM (external asset manager) would connect his PMS (portfolio management system), where he would manage his customer data (CRM) as well as the portfolios associated to the particular customer. Through the PMS he would use the 'Customer API' to open a new client at his custodian of choice, provide KYC data and trigger the account opening for a new safekeeping account. After a successful opening and the initial fund flows into the account, the PMS would use the 'Custody API' to fetch data related to the available funds in the newly created account. Through the 'Trading API' the PMS would send investment decisions by the EAM to the bank (i.e. purchase of stock etc.). After a successful execution, the details of the trade - bookings, fees, taxes etc. - again would be available through the 'Custody API'.

