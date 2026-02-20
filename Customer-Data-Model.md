## Highlevel entities

```mermaid
erDiagram

    Customer {
        *string type "single, joint, etc"
        string status
        *string name
        string segment
        string mainAddress
        object[] personRelationList "function, signature etc."
    }

    Mandate {
        string type
        string strategy
        object[] feeList
        object[] accountList
        object[] correspondenceList
        object[] powerOfAttorneyList
        object[] expectedFundFlowList
    }

    Person {
        *string type "natural, legal"
        string name
        date birthDate
        string countryOfDomicile
        object[] addressList
        object[] taxStatusList
        object[] educationList
        object[] employmentList
        object[] wealthSourcesList
        boolean isPep
        boolean isFatca 
    }

    Account {
        *string type "safekeeping, cash"
        *string number
    }

    Correspondence {
        object address
        object contact
    }

    customerToPersonRelation {
        string function
        string signature
        object person
    }

    Customer ||--|{ customerToPersonRelation : "has multiple" 
    Customer ||--o{ Mandate : "has multiple" 

    Mandate ||--o{ Account : "has multiple Products/Accounts" 
    Mandate ||--o{ Correspondence : "has multiple" 
    
    customerToPersonRelation }o--|| Person : "has multiple" 
    Person }o--|| Person : "has multiple family members etc." 


```