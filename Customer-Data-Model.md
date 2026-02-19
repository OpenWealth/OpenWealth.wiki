Highlevel entities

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


%% Relation-Definition-Objects -------------------------------

    customerToPersonRelation {
        string function
        string signature
        object person
    }


%% Beziehungen

    Customer ||--|{ customerToPersonRelation : hasMultiple
    Customer ||--o{ Mandate : hasMultiple

    Mandate ||--o{ Account : "has multiple Products"
    Mandate ||--o{ Correspondence : hasMultiple  
    
    customerToPersonRelation }o--|| Person : hasMultiple
    Person }o--|| Person : "has multiple family members etc."


```