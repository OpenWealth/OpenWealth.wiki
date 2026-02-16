## Introduction

In the present use-case we demonstrate how a the OpenWealth Customer API should be used in order to onboard a natural person with Swiss citizenship and Swiss domicile at a partner custodian bank.

In Switzerland the legal and compliance framework around **external asset managers (EAM)** (“externe Vermögensverwalter” / “independent asset managers”) and **custodian banks** (Depotbanken) — even when the underlying client is a *natural person with Swiss citizenship and Swiss domicile* — centres heavily on **Know-Your-Customer (KYC)** and **anti-money laundering (AML)** obligations. These rules are designed to make sure the bank *knows and can verify* the identity, ownership and background of the client and the assets involved before —— and during —— the relationship.

The EAM wants to onboard a new client, which is a natural person with Swiss citizenship and Swiss domicile. The following information (in order) must be provided:

- Full identity and contact data for the natural person
- Proof of identity documents (certified)
- Confirmation of beneficial ownership
- Source of funds documentation
- Investment mandate and contractual authority documents
- Tax status/self-certification

In the following we will describe a good practice on how the EAM can provide the required information to the custodian bank using OpenWealth Customer APIs.

**Sequence diagram of an an onbording process with data flows**
```mermaid
sequenceDiagram
    actor EAM
    actor Custodian
    EAM->>EAM: Collection of customer data
    rect rgb(191, 223, 255)
    EAM->>Custodian: Create 'Customer onboarding' Task<br>including minimal initial data
    Custodian->>EAM: Fetch Task status and output objects:<br>Customer and Person(s)
    end
    rect rgb(191, 223, 255)
    EAM->>Custodian: Upload proof of identity
    EAM->>Custodian: Upload confirmation of beneficial ownership
    EAM->>Custodian: Add source of funds documentation
    EAM->>Custodian: Add contact data
    EAM->>Custodian: Add expected fund flows
    EAM->>Custodian: Add tax status / self-certification
    end
    rect rgb(191, 223, 255)
    EAM->>Custodian: Create 'Mandate opening' Task<br>includingminimal initial data
    Custodian->>EAM: Fetch Task status and output objects:<br>Mandate, Products (Accounts)
    end
    rect rgb(191, 223, 255)
    EAM->>Custodian: Upload  Investment mandate<br>and contractual authority documents
    EAM->>Custodian: Add power of attorney data
    end
    rect rgb(191, 223, 255)
    Custodian->>EAM: Fetch Task (customer & mandate) status
    end
```

## 1. **Client Identification & Due Diligence (KYC/AML)**

### Background

Swiss law and banking practice require the bank to verify *who the client is* and *why the relationship exists*. EAMs often prepare and transfer this information to the bank: ([Swiss Bankers Association](https://www.swissbanking.ch/en/financial-centre/information-for-bank-clients-and-companies/information-for-bank-clients))

### Required Information

- **Full legal name**
- **Date and place of birth**
- **Swiss citizenship and domiciled address**
- **Official identification** — passport or national ID (certified copies)
- **Contact details** (mail, phone, email)
  This supports the bank’s internal KYC procedures. ([Swiss Bankers Association](https://www.swissbanking.ch/en/financial-centre/information-for-bank-clients-and-companies/information-for-bank-clients))
- Certified copies of ID.
- Evidence confirming domicile *if not obvious* (utility bill, tax return).
  Swiss banks must record these elements as part of their due diligence. ([kyc.io](https://kyc.io/country/ch/switzerland))

### Formal delivery
TBD

------

## 2. **Beneficial Ownership Declaration (when relevant)**
### Background

Although this is currently most critical for corporate or trust relationships, custodians need to know the **beneficial owner** of assets even when an intermediary is involved. If the EAM holds or manages assets “for you” on paper, the bank must *document that you — the client — are the true owner*. This typically means: ([Swiss Bankers Association](https://www.swissbanking.ch/_Resources/Persistent/6/2/e/e/62eec3df0685e359c5a376dfca79dec8b908ea9c/SBA_Agreement_CDB_2020_EN.pdf))

### Required information
- A **written declaration** of beneficial ownership of all assets being deposited.
- If any other person benefits or holds rights (e.g., inheritance, trust situation), that must be disclosed. ([Swiss Bankers Association](https://www.swissbanking.ch/_Resources/Persistent/6/2/e/e/62eec3df0685e359c5a376dfca79dec8b908ea9c/SBA_Agreement_CDB_2020_EN.pdf))

This is part of Swiss banks’ ongoing obligations under the banking due-diligence standards.

### Formal delivery
TBD

------

## 3. **Source of Funds / Funds Origin Documentation**
### Background

Swiss AML and due-diligence expectations require the bank to understand where the assets come from, especially for larger deposits or transfers. The EAM usually collects and forwards this: ([Swiss Bankers Association](https://www.swissbanking.ch/en/financial-centre/information-for-bank-clients-and-companies/information-for-bank-clients))

### Required information:

- **Tax returns or wage slips**
- **Sale of real estate / business**
- **Inheritance documents**
- Documentation explaining major portfolio movements

Banks may ask follow-up questions to complete their risk assessment. ([Swiss Bankers Association](https://www.swissbanking.ch/en/financial-centre/information-for-bank-clients-and-companies/information-for-bank-clients))

### Formal delivery
TBD

------

## 4. **Purpose and Nature of the Relationship**
### Background

Banks must understand *why* the account and managed portfolio exist. ([Swiss Bankers Association](https://www.swissbanking.ch/en/financial-centre/information-for-bank-clients-and-companies/information-for-bank-clients))

### Required information

- **Investment mandate / client objectives**
- **Risk profile and investment strategy**
- **Type of assets held**
- **Expected transaction patterns and frequency**

This helps the bank set appropriate monitoring standards under AML and internal policies.

### Formal delivery
TBD

------

## 5. **Contractual and Regulatory Documents**
### Background
In addition to client data, the EAM typically sends to the custodian:

### Required information
- Asset Management Agreement
  - Copy of the formal contract between client and EAM
  - Scope of mandates and trading authority
- Power of Attorney / Signing Rights
  - Documentation showing who can instruct the bank on transactions
  - The EAM often holds a *limited power of attorney* on behalf of the client
- Regulatory Compliance Status
  - If the EAM or custodian acts under a regulatory regime (e.g., FINMA requirements), document evidence of internal controls, AML compliance, organizational structure, etc. ([Eidgenössische Finanzmarktaufsicht FINMA](https://www.finma.ch/bewilligung/vermoegensverwalter-und-trustees/vermoegensverwalter/))

### Formal delivery
TBD

------

## 6. **Tax-Related Information (CRS / FATCA / Swiss Reporting)**
### Background
Even for Swiss citizens domiciled in Switzerland, banks follow automatic reporting standards:

### Required information
- **Self-certification of tax status**
- Swiss Taxpayer Identification Number
- Other jurisdictions of tax liability (if relevant)

This allows the custodian to comply with international reporting frameworks like CRS. ([crs.hsbc.com](https://www.crs.hsbc.com/en/hbch/switzerland/frequently-asked-questions))

### Formal delivery
TBD
