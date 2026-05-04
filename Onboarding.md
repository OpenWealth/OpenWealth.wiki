## Background

In the present use-case we demonstrate how a the OpenWealth Customer API should be used in order to onboard a natural person with Swiss citizenship and Swiss domicile at a partner custodian bank.

In Switzerland the legal and compliance framework around **external asset managers (EAM)** (“externe Vermögensverwalter” / “independent asset managers”) and **custodian banks** (Depotbanken) — even when the underlying client is a *natural person with Swiss citizenship and Swiss domicile* — centres heavily on **Know-Your-Customer (KYC)** and **anti-money laundering (AML)** obligations. These rules are designed to make sure the bank *knows and can verify* the identity, ownership and background of the client and the assets involved before —— and during —— the relationship.

The EAM wants to onboard a new client, which is a natural person with Swiss citizenship and Swiss domicile. The following information (in order) must be provided:

- Full identity and contact data for the natural person
- Proof of identity documents (certified)
- Confirmation of beneficial ownership, i.e.
  - A written declaration of beneficial ownership of all assets being deposited.
  - If any other person benefits or holds rights (e.g., inheritance, trust situation), that must be disclosed.
- Source of funds documentation, i.e.
  - Tax returns or wage slips
  - Sale of real estate / business
  - Inheritance documents
  - Documentation explaining major portfolio movements
- Purpose and nature of relationship
  - Investment mandate / client objectives
  - Risk profile and investment strategy
  - Type of assets held
  - Expected transaction patterns and frequency
- Investment mandate and contractual authority documents 
  - Asset Management Agreement
    - Copy of the formal contract between client and EAM
    - Scope of mandates and trading authority
  - Power of Attorney / Signing Rights
    - Documentation showing who can instruct the bank on transactions
    - The EAM often holds a *limited power of attorney* on behalf of the client
  - Regulatory Compliance Status
    - If the EAM or custodian acts under a regulatory regime (e.g., FINMA requirements), document evidence of internal controls, AML compliance, organizational structure, etc.
- Tax status/self-certification
  - Self-certification of tax status
  - Swiss Taxpayer Identification Number
  - Other jurisdictions of tax liability (if relevant)

## Business process

OpenWealth follows a case centric approach for data delivery by the EAM to the custodian bank, which means that the EAM's system will first create a case at the custodians API containing structured data for the given use case. In a second step the EAM will upload necessary documents, i.e. passport copy, contractual agreement, evidence for source of funds etc. and then submit the case. The asynchronous processing on the custodian side allows to request additional information in the form of a form, a questionnaire or additional structured data if necessary, by using the case object as coordination and communication item between the two parties.
In a minimal flow the steps would involve the following:

- **Step 1** Create case including structured data for customer, person and mandate entities
- **Step 2** Upload required documents to the case
- **Step 3** Submit the case and trigger processing
- **Step 4** Await customer clearing by polling or notification
- **Optional Step** Add/Upload/Fill additional requested data - structured data, documents, forms
- **Step 5** Read output resources including ID's: customer, mandate, person, accounts etc.

```mermaid
flowchart TD
    A[<b>Step 1</b><br>Create Case<br>including structured data] --> B[<b>Step 2</b><br>Upload required docs\nAttach PDFs - IDs, proofs]
    B --> C[<b>Step 3</b><br>Submit Case\nTrigger processing]
    C --> D[<b>Step 4</b><br>Await Customer Clearing\nPolling or webhook]
    D -.-> O[<b>Optional Step</b>\nadd/upload/fill\nadditional data]
    O -.-> D
    D --> E[<b>Step 5</b><br>Read Output Resources\nincluding IDs]
```

## Technical process

- **Step 1:** Create Case

The case is created through CRUD operation at custodians API:

```
POST /cases HTTP/1.1
Content-Type: application/json
{
  "type": "mandateOpening",
  "status": "draft",
  "title": "Mandate opening of Urs Muster",
  "content": {
    "type": "discretionary",
    "referenceCurrency": "CHF",
    "customer": {
      "name": "Urs Muster",
      "type": "individual",
      "customerToPersonRelationList": [
        {
          "relationType": "accountOwner",
          "person": {
            ...
          }
        }
      ]
    }
  }
}

# Response 201
{
  "id": "case_123",
  "type": "mandateOpening",
  "status": "draft",
  "title": "Mandate opening of Urs Muster",
  ...
}
```
Sample payload: url tbd

- **Step 2:** - Upload documents

TBD