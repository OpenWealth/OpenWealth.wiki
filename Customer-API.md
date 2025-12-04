Open the spec in Swagger here (Customer API V2): <a href="https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/OpenWealth/OpenWealth/refs/heads/main/customerManagementAPI.yaml" target="_blank">Customer API</a>

# OpenWealth Customer API

**Entity Model Overview**

The Customer API provides the data foundation for onboarding new clients and maintain the client-data during the customer-lifecycle within the OpenWealth ecosystem.

It ensures that the involved Customers, Mandates, Persons, and their relationships are represented in a consistent, correct and API-ready way.

The conceptual model follows these principles:

* **Customer** = legal party (natural or legal person) receiving wealth management services. Unique in it's constellation, a **customer** can be comprised of one or more persons.

* **Mandate** = contracted service relationship between Customer and Wealth Manager

* **Person** = natural person linked to Customers and/or Mandates in defined roles

* **Relationship Entities** = structures that standardize roles and contain information on the nauture of the relationship between entities between the main entities

Reference:
https://github.com/OWGreg/OpenWealth_Customer_API_V3/blob/main/CLM_EM_V3_full_design.md


***


## 1. Customer (Parent Entity)

The Customer entity is the top-level parent in the Customer API.
A Customer may be:

* one or multiple natural person

* a legal entity (company, foundation, association) - currently out of scope for V3

* a trust or fiduciary structure - currently out of scope for V3

* an insurance vehicle - currently out of scope for V3

* any other client structure receiving wealth services

* It represents the legal contracting party and acts as the root container for Mandates.

**Cardinalities**

* One Customer may have zero to many Mandates

* One Customer may be linked to zero to many Persons through Customer2Person

* Customers may be linked to each other (e.g., group structures, trust frameworks)

```mermaid

erDiagram
    CUSTOMER ||--o{ MANDATE : "has mandates"
    CUSTOMER ||--o{ CUSTOMER2PERSON : "linked to persons"
    CUSTOMER ||--o{ CUSTOMER2CUSTOMER : "structure link"
    CUSTOMER2PERSON }o--|| PERSON : "role holder"

```

**Description**

The Customer entity enables:

* Representation of individuals and complex structures (families, corporates, trusts, foundations)

* Grouping of assets and mandates

* Regulatory classification (client type, investor category, DoA frameworks)

* A unified root entity for onboarding and lifecycle processes


## 2. Mandate

A Mandate represents the contractual or operational agreement between the Customer and the Wealth Manager.
It defines what service is provided, under which conditions, and with which delegation or limitations.

**Cardinalities**

* A Mandate belongs to exactly one Customer

* A Mandate may have multiple Persons associated via Mandate2Person

* A Customer may hold multiple Mandates

```mermaid

%% 
erDiagram
    CUSTOMER ||--o{ MANDATE : "parent"
    MANDATE ||--o{ MANDATE2PERSON : "role assignment"
    MANDATE2PERSON }o--|| PERSON : "role holder"

```

**Description**

A Mandate typically covers:

* Service type (Advisory, Discretionary, Execution-Only, etc.)

* Delegation rights (DoA)

* Regulatory constraints

* Operational settings (reporting, execution rules, investment guidelines)

Mandates are the transactional containers tying Customer, Persons, accounts, and services together.
