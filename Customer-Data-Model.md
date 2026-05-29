This document describes the main business objects exchanged through the Customer API, the relationships between them, and how they are represented on the interface. The intent is to establish a shared vocabulary between the custody bank and the external party (typically a WealthTech such as a CRM or PMS), so that every party reads the same meaning into the same field.

For each entity the document gives a short business definition, calls out the conventions that are not obvious from the schema alone (allowed values, mandatory attributes, discriminators) and provides a compact schema diagram. The lifecycle aspects — how these entities are created, modified or removed through cases — are intentionally not repeated here; they are described in [Customer API](customer-api).

The main entities of the API are:

- [Customer](#customer) — the contractual counterparty of the custody bank; the anchor under which mandates are held.
- [Person](#person) — a natural or legal person who participates in one or more customer relationships.
- [Mandate](#mandate) — the contractual agreement under which the bank manages a customer's assets (discretionary, advisory, execution-only, …).
- [PowerOfAttorney](#powerofattorney) — the right granted to a person, other than the customer, to act on a mandate.
- [Correspondence](#correspondence) — the addressing, salutation and communication configuration used by the bank to reach the customer on a given mandate.
- [Relations](#relations) — the typed connections between persons and customers (`PersonToCustomerRelation`) and between persons themselves (`PersonToPersonRelation`) that carry the role and signing-power metadata of the relationship.

## High-level entity model

The API is organised around a small set of main resources. `Customer`, `Person` and `Mandate` are the central business objects; `PowerOfAttorney` and `Correspondence` describe how a mandate is operated; relation entities (`PersonToCustomerRelation`, `PersonToPersonRelation`) capture how persons participate in customer relationships and how they relate to one another.

```mermaid
erDiagram

    Customer {
        *string name
        *string type "individual, groupOfIndividuals, legalEntity, etc."
        string status
        string referenceCurrency
        object mainAddress
        object[] personToCustomerRelationList
    }

    Mandate {
        *string type "discretionary, advisory, executionOnly, other"
        *string referenceCurrency
        string name
        object[] correspondenceList
        object[] powerOfAttorneyList
        object[] expectedFundFlowList
    }

    Person {
        *string type "naturalPerson, legalPerson"
        string countryOfDomicile
        string language
        object[] taxDomicileList
        object[] personToPersonRelationList
    }

    PowerOfAttorney {
        *string type "general, limited, informationOnly, etc."
        string personFunction
        object person
    }

    Correspondence {
        object salutation
        object address
        object communication
    }

    PersonToCustomerRelation {
        *string relationType "accountOwner, beneficialOwner, etc."
        string signatoryRight
        object person
    }

    PersonToPersonRelation {
        *string relation "isSpouseOf, isParentOf, etc."
        string relatedPersonId
    }

    Customer ||--|{ PersonToCustomerRelation : "has multiple"
    Customer ||--o{ Mandate                   : "has multiple"

    Mandate  ||--o{ Correspondence            : "has multiple"
    Mandate  ||--o{ PowerOfAttorney           : "has multiple"

    PersonToCustomerRelation }o--|| Person    : "refers to"
    PowerOfAttorney          }o--|| Person    : "granted to"
    Person                   ||--o{ PersonToPersonRelation : "has multiple"
    PersonToPersonRelation   }o--|| Person    : "refers to"
```

A separate `Case` resource wraps every lifecycle operation (onboarding, mandate opening, modification, removal) and carries one of these entities as its `content`. The case workflow is described in [Customer API](customer-api) and is therefore not repeated here.

## Customer

A customer is the person or entity that enters into a contractual agreement with the custody bank. It serves as the legal and operational anchor under which one or more mandates are managed.

Under Swiss law, a customer may be:
- A single natural or legal person, or
- Multiple persons acting jointly, such as joint account holders, simple partnerships (*einfache Gesellschaft*) formed for shared asset ownership, or other multi-party arrangements with collective rights and obligations.

The `type` attribute distinguishes these cases (`individual`, `groupOfIndividuals`, `legalEntity`, `foundation`, `insuranceCompany`, `institutionalInvestor`, `bank`, `other`). The persons participating in the customer relationship are not embedded directly but expressed through the `personToCustomerRelationList`, which carries the role (account owner, beneficial owner, authorised signatory, …) of each person.

```mermaid
erDiagram
    Customer {
        *string id
        string number "proprietary customer number of the custody bank"
        *string name
        *enum type "individual, groupOfIndividuals, legalEntity, foundation, insuranceCompany, institutionalInvestor, bank, other"
        enum status "active, inactive"
        string referenceCurrency
        string openingDate
        object mainAddress
        enum salutation
        string salutationOverride
        string language
        object[] personToCustomerRelationList
        string bankAdvisor
    }
```

## Person

A person is any entity that the law recognises as having rights and obligations:

- **Natural persons** — human beings with inherent legal capacity from birth.
- **Legal persons** — organisations or entities (such as corporations, associations, or foundations) granted legal personality by law, enabling them to act, own property, enter contracts and be held liable.

`Person` is a discriminated union over `NaturalPerson` and `LegalPerson` (discriminator: `type`). Both variants share a common `PersonBase` carrying identification, domicile, language and the `personToPersonRelationList` that captures relations between persons (spouse, parent, employee, fiduciary, …).

```mermaid
erDiagram
    NaturalPerson {
        *string id
        *enum type "naturalPerson"
        string countryOfDomicile
        string language
        string openingDate
        object[] taxDomicileList
        *string givenName
        string middleName
        *string lastName
        string title
        *string dateOfBirth
        string dateOfMarriage
        string dateOfDeath
        enum gender
        *object[] nationalityList
        enum civilStatus
        string countryOfBirth
        object[] tinList
        object income
        object wealth
        object employment
        object education
        boolean isPep
        boolean isFatca
        object[] personToPersonRelationList
    }

    LegalPerson {
        *string id
        *enum type "legalPerson"
        string countryOfDomicile
        string language
        string openingDate
        object[] taxDomicileList
        *string organisationName
        string legalForm
        string lei
        boolean domicilaryCompany
        string additionalInformation
        object[] personToPersonRelationList
    }
```

## Mandate

A mandate is a contractual agreement under Swiss law in which a customer (the principal) instructs an asset/wealth manager (the agent) to manage their assets with care and in the customer's best interest. It is governed primarily by the rules on *Auftrag* (Art. 394 ff. OR).

The `type` attribute distinguishes how the bank operates the mandate (`discretionary`, `advisory`, `executionOnly`, `other`). A mandate belongs to exactly one customer (`customerId` / embedded `customer`) and aggregates the operational sub-resources that govern how it is run: how mail is sent to the customer (`correspondenceList`), who may act on the mandate besides the customer (`powerOfAttorneyList`) and which fund flows are expected (`expectedFundFlowList`).

```mermaid
erDiagram
    Mandate {
        *string id
        string customerId
        object customer
        *enum type "discretionary, advisory, executionOnly, other"
        string name
        *string referenceCurrency
        string openingDate
        object[] correspondenceList
        object[] powerOfAttorneyList
        object[] expectedFundFlowList
    }
```

## PowerOfAttorney

A power of attorney grants a person other than the customer the right to act on a mandate. It is always attached to a specific mandate (`mandateId`) and references the person who is granted the right (`personId` or embedded `person`). `type` distinguishes the scope of the power (`general`, `limited`, `informationOnly`, `durable`, `nonDurable`, `springing`, `other`); `personFunction` describes the functional role of that person in the context of the mandate.

```mermaid
erDiagram
    PowerOfAttorney {
        *string id
        string mandateId
        *enum type "general, limited, informationOnly, durable, nonDurable, springing, other"
        string personId
        object person
        enum personFunction
    }
```

## Correspondence

Correspondence describes how the bank addresses and reaches the customer in the context of a specific mandate (`mandateId`): the salutation to use, the postal address and, where applicable, additional communication channels. Multiple correspondence configurations can be attached to a mandate to cover different reception scenarios.

```mermaid
erDiagram
    Correspondence {
        *string id
        string mandateId
        *enum salutation
        string salutationOverride
        string receptionRestriction
        string careOf
        string toTheAttentionOf
        object address
        object communication
    }
```

## Relations

The API models the connections between business objects through dedicated relation entities rather than direct references. This keeps the role-specific attributes (signatory rights, beneficial-owner flag, type of family relation, …) attached to the relationship itself rather than to the related party.

### PersonToCustomerRelation

Connects a person to a customer and qualifies the role of the person in that customer relationship. Used inside `Customer.personToCustomerRelationList`. The `relationType` enum captures common roles (`accountOwner`, `beneficialOwner`, `registeredOwner`, `authorisedSignatoryIndividual`, `authorisedSignatoryCollective`, `beneficiary`, `externalAssetManagerFirm`, `externalAssetManagerEmployee`, `ownerParentalAuthority`, `other`); `signatoryRight` describes the signing power (`individually`, `inTwos`, `inThrees`, `fourway`, `none`, `other`).

```mermaid
erDiagram
    PersonToCustomerRelation {
        *string id
        string customerId
        string personId
        object person
        *enum relationType "accountOwner, beneficialOwner, ..."
        enum signatoryRight "individually, inTwos, ..."
    }
```

### PersonToPersonRelation

Connects two persons and qualifies the nature of the relationship between them. Used inside `Person.personToPersonRelationList`. The `relation` enum covers the most common family, professional and fiduciary relationships (`isSpouseOf`, `isParentOf`, `isChildOf`, `isRegisteredPartnerOf`, `isGuardianshipOf`, `isEmployerOf`, `isFiduciaryOf`, …); `additionalInformation` is used for the `other` case.

```mermaid
erDiagram
    PersonToPersonRelation {
        *enum relation "isSpouseOf, isParentOf, ..."
        string relatedPersonId
        string additionalInformation
    }
```

### Embedding vs. referencing

For every relation that points to another resource (e.g. `person` in `PersonToCustomerRelation` and `PowerOfAttorney`, `customer` in `Mandate`) the schemas accept the relationship in two equivalent forms:

- **By object id** (`personId`, `customerId`) — when the referenced resource already exists at the bank.
- **By embedded object** (`person`, `customer`) — when the referenced resource is created together with the parent (typically inside a case during onboarding).

Producers and consumers can pick whichever form fits the use case.
