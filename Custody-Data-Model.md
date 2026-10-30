In the following we will describe the essential data objects, their relations and their interface representation. We will highlight conventions an try to enhance a common understanding of these objects.

- [Customer](#customer)
- [Portfolio](#portfolio)
- [Account](#account)
- [Financial Instruments](#financial-Instrument)
- [Position](#position)
- [Transaction](#transaction)
- [Movement](#movement)
- [Credit Limit](#credit-limit)

## Customer

The customer entity describes the business (contractual) partner of the custodian bank. This can be a natural person, a legal person or a person association. In the case of legal persons the customer is usually the account holder and beneficial owner of the associated accounts. The customer must be uniquly identified with an id used in the api.


## Portfolio

A portfolio is an entity that contains a collection of accounts. The portfolio belongs to a customer.

> ***Note:***
Custodian banks have a heterogeneous understanding of the entity portfolio. For some it is equivalent to a safekeeping account (as described in the next section) and for others the portfolio is a container for for a set of accounts, both safe keeping and cash accounts. In the context of OpenWealth a Portfolio is not a mandatory information. It is treated as additional data for grouping and reporting purposes

Examples of account relations:

Example1

```mermaid
graph TD;
    Portfolio-And-Safekeeping-Account --- Cash-Account-1;
    Portfolio-And-Safekeeping-Account --- Cash-Account-2;
```

Example 2

```mermaid
graph TD;
    Portfolio --- Safekeeping-Account-1;
    Portfolio --- Cash-Account-1;
    Portfolio --- Cash-Account-2;
```

## Account

An account is an entity that describes a basket/container of financial instruments. Each account must be associated to a customer (typically the account holder and beneficial owner) and is usually enclosed in a portfolio. There mainly two types of accounts:

- Cash Account
- Safekeeping Account

An account must by identified by a unique reference, the account number. Most cash accounts (and some safekeeping accounts) should also have an [IBAN](https://en.wikipedia.org/wiki/International_Bank_Account_Number) - International Bank Account Number - associated to it.

The cash account is as commonly understood a container for holdings of a currency. In this case the currency can be looked at as the financial instrument identified by its ISO3 currency code. In the case of a cash account the ladder holds only one financial instrument.
The safekeeping account is commonly used es a container for exchange traded instruments. The financial instrument is typically identified by an [ISIN](https://en.wikipedia.org/wiki/International_Securities_Identification_Number) - International Securities Identification Number. However there are many more instrument types that need to be considered, such as OTC products, like FX Forwards, currency & interest swaps, cryptocurrencies etc.


## Financial Instrument

A financial instrument is an entity that desribes a monetary contract, which confers a right or claim against some counterparty in the form of a payment, equity ownership or dividends (stocks), debt (bonds, loans, deposit accounts), currency (forex), or derivatives (futures, forwards, options, and swaps). Financial instruments can be segmented by asset class, and as cash-based, securities, or derivatives.
An exchange traded financial instrument is typically identified by an [ISIN](https://en.wikipedia.org/wiki/International_Securities_Identification_Number) - International Securities Identification Number. Many other instrument types such as OTC products, like FX Forwards, currency & interest swaps, cryptocurrencies etc. have proprietary ways of identification.
In the context of OpenWealth the identification of the financial instrument is mandatory. In addition all properties (such as contract size, price factor, denomination, derivative figures etc.) required for a correct valuation of the instrument should be added to the properties. There are many classification schemes available for the classification of an instrument. OpenWealth proposes to use ISO 10962 as the standard classification of an instrument

## Position

A position represents a specific quantity or number of units of a financial instrument held in an account. It contains the information required for valuation at a given date and time — for example, price, price type, and price currency. How positions are identified varies by core banking or securities‑accounting systems: some treat each acquired lot as a distinct position, while others identify a position by the combination of account, instrument identifier, exchange, and currency. OpenWealth requires every position to have a unique identifier, but custodians remain free to follow their own internal identification conventions.

**Entity Relationships of a position**

```mermaid
erDiagram
    Account ||--|{ Position : contains
    Account {
        string id
        string type
        string number
        string iban
        string referenceCurrency
        object portfolioInformation
    }
    Position }|--|| FinancialInstrument : references
    Position {
        string id
        object quantity
        string currency
        object financialInstrument
        object account
        object price
        object accruedInterest
        object valuation
    }
    FinancialInstrument {
        string name
        string type
        object[] identificationList
    }
    Portfolio ||--|{ Account : contains
    Portfolio {
        string identification
        string referenceCurrency
    }
```

## Transaction

A transaction is an entity that describes an agreement of trade of financial wealth or a business event caused by the held instrument that may result in change of holding or risk. Properties are the transaction type, dates related to the agreement, related account and customer, etc. Examples of transactions simple transfer of cash, a purchase of exchange-traded security, a confirmation of revenue or right distribution of a holding, a forward foreign exchange transaction, etc. A transaction encloses one or more movements of financial instruments in a given account.

**Entity Relationships of a transaction**

```mermaid
erDiagram
    Transaction ||--|{ Movement : contains
    Transaction {
        string transactionId "The banks unique identification"
        string customerId
        string type
        date transactionDate
        bool reversalIndicator
        bool endOfDayIndicator
        string reference
        object[] movementList
        object triggeringFinancialInstrument
    }
    Movement }|--|| Account : references
    Movement {
        string type
        object quantity
        object account
        object financialInstrument
        object price
    }
    Account {
        string id
        string type
        string number
        string iban
        string referenceCurrency
    }
    Movement }|--|| FinancialInstrument : references
    FinancialInstrument {
        string type      
        string name
        object[] identificationList
    }
    Portfolio ||--|{ Account : contains
    Portfolio {
        string identification
        string referenceCurrency
    }
```

## Movement

A movement is an entity that describes a change in units of a particular financial instrument in a given account. Typically a prize is associated with the movement, for example, the purchase price of a security. A transaction encloses one or more movements of one or more financial instruments. A purchase of a stock for example can consist of the purches units of the particular stock and a number of movements on the associated cash account, such as gross amount (units * price), brokerage fee, stamp and/or other local taxes.

## Credit Limit

>this section will apply only in v4 of the API

A credit limit is the maximum amount of credit a custodian bank grants a customer. Credit limits are retrieved per customer (`/customers/{customerId}/limits`) and must be uniquely identified with an id. Credits held by the customer (financial instruments of type `credit`) reference the limit they draw on through `limitId`, so several credits can share one limit.

The type of a credit limit describes how it is secured:

- `lombard`: secured by pledged assets such as securities or account balances.
- `mortgage`: secured by real estate.
- `unsecured`: granted without collateral.
- `guarantee`: a limit for guarantees issued on behalf of the customer.
- `other`: any other type of credit limit.

All amounts of a credit limit are expressed in its reference currency, including the market value of its collateral:

- `limit`: the maximum principal amount allowed by the credit contract.
- `lendingValue`: the maximum amount the bank is willing to lend based on the current value of the collateral.
- `usage`: the amount of the limit currently in use.

A secured limit lists its collateral in `collateralList`. Each collateral item is an account balance (`account`), a financial instrument position (`instrument`, with `positionId` pointing to the position) or another asset (`other`). The lending value ratio is the percentage of the market value the bank lends against. The lending value of a limit is typically the sum of `marketValue` × `lendingValueRatio` / 100 over its collateral, and the amount still available is the lower of `limit` and `lendingValue`, minus `usage`.

> ***Example:***
A lombard limit of CHF 100,000 is secured by Novartis shares with a market value of CHF 50,000 (lending value ratio 70%) and a cash balance of CHF 20,000 (ratio 90%). The lending value is 35,000 + 18,000 = CHF 53,000. With a usage of CHF 25,000, the customer can draw a further CHF 28,000.

**Entity Relationships of a credit limit**

```mermaid
erDiagram
    Customer ||--o{ CreditLimit : has
    Customer {
        string id
    }
    CreditLimit ||--o{ Collateral : "secured by"
    CreditLimit {
        string id
        string type "lombard, mortgage, unsecured, guarantee, other"
        string referenceCurrency
        number limit "Maximum principal amount allowed by the credit contract"
        number lendingValue "Maximum amount lendable based on the collateral value"
        number usage "Amount of the limit currently in use"
        object[] collateralList
    }
    Credit }o--o| CreditLimit : "draws on"
    Credit {
        string type "credit"
        string name
        object principalAmount
        object interestRate
        string limitId
    }
    Collateral {
        string type "account, instrument, other"
        string name
        object quantity
        number marketValue "In the reference currency of the credit limit"
        number lendingValueRatio "Percentage of the market value that can be lent"
        string positionId
        object account
        object financialInstrument
    }
    Collateral }o--o| Account : references
    Account {
        string id
        string type
        string number
        string iban
        string referenceCurrency
    }
    Collateral }o--o| FinancialInstrument : references
    FinancialInstrument {
        string type
        string name
        object[] identificationList
    }
    Collateral }o--o| Position : references
    Position {
        string id
    }
```
