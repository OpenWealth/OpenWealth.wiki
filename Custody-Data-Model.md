# Trading API entity model

This page describes the essential data objects of the Trading API, their relations and their interface representation. It highlights conventions and aims to build a common understanding of these objects. For the exact contract see the [API specification](../API.yaml).

- [Customer](#customer)
- [Account](#account)
- [Financial Instrument](#financial-instrument)
- [Order, Allocation and Legs](#order-allocation-and-legs)
- [Order status](#order-status)
- [Quote and Legs](#quote-and-legs)
- [Execution](#execution)
- [Event Subscription and Notification](#event-subscription-and-notification)

Two parties appear throughout this page. The **instructing party** sends the order and is usually a third party provider (TPP). The **confirming party** receives and confirms it and is usually the custodian bank.

## Customer

The customer entity describes the business (contractual) partner of the custodian bank. This can be a natural person, a legal person or a person association. The customer is usually the account holder of the associated accounts and is often also their beneficial owner.

A customer is uniquely identified in the API by its `id`. Its `number` holds the customer number used by the custodian.

## Account

An account is an entity that describes a basket or container of financial instruments. An account is associated to a customer through its `customerId`. There are two main types of accounts, and the `type` property also allows `other`:

- **Cash account** (`cashAccount`): a container for holdings of one currency. The currency can be looked at as the financial instrument, identified by its ISO 4217 currency code, so a cash account holds only one financial instrument.
- **Safekeeping account** (`safekeepingAccount`): commonly a container for exchange traded instruments, typically identified by an [ISIN](https://en.wikipedia.org/wiki/International_Securities_Identification_Number) (International Securities Identification Number). It can also hold other instrument types, such as OTC products like FX forwards, currency and interest swaps, or cryptocurrencies.

An account is uniquely identified in the API by its `id`, which is what allocations refer to. Its `number` holds the account number used by the custodian. Most cash accounts and some safekeeping accounts should also have an [IBAN](https://en.wikipedia.org/wiki/International_Bank_Account_Number) (International Bank Account Number), but the IBAN should not be used as the account `id`.

`referenceCurrency` is the currency of a cash account and the reference currency of a safekeeping account. `accessType` shows whether the requesting user has `read` or `write` access to the account.

**Entity relationships of a customer and its accounts**

```mermaid
erDiagram
    Customer ||--o{ Account : customerId
    Customer {
        string id
        string number
    }
    Account {
        string id
        enum type "cashAccount, safekeepingAccount, other"
        string number
        string iban
        string referenceCurrency
        string customerId
        enum accessType "read, write"
    }
```

## Financial Instrument

A financial instrument is an entity that describes a monetary contract, which confers a right or claim against some counterparty in the form of a payment, equity ownership or dividends (stocks), debt (bonds, loans, deposit accounts), currency (forex), or derivatives (futures, forwards, options and swaps). Financial instruments can be segmented by asset class, and as cash-based, securities or derivatives.

The identification of the financial instrument is mandatory. It consists of an `identifier` and the `type` of that identifier. An exchange traded instrument is typically identified by an ISIN. Many other instrument types, such as OTC products, have proprietary ways of identification.

| Identification type | Identifier |
| --- | --- |
| `isin` | International Securities Identification Number |
| `iso4217` | ISO 4217 currency code |
| `digitalAssetTicker` | Ticker of a digital asset |
| `tickerSymbol` | Letters identifying a stock traded on an exchange |
| `valoren` | Swiss securities, assigned by the Swiss numbering agency |
| `wertpapier` | German Wertpapierkennnummer (WKN) |
| `sicovam` | French securities |
| `belgian` | Belgian securities |
| `dutch` | Dutch securities |
| `common` | Common code used by Clearstream and Euroclear |
| `cusip` | Committee on Uniform Securities Identification Procedures number, for US securities |
| `sedol` | Stock Exchange Daily Official List number, from the London Stock Exchange |
| `ric` | Reuters Instrument Code |
| `bloomberg` | Assigned by Bloomberg |
| `cta` | Assigned by the Consolidated Tape Association |
| `quick` | Assigned by the Japanese QUICK scheme |
| `otherProprietaryIdentification` | Proprietary identifier of an institution or organisation |

Other properties should be added when they are needed to fully specify the instrument: `unitType` (for example for precious metals), `expiryDate` and `contractSize`, and for derivatives `exercisePrice`, `exerciseStyle`, `optionType` and `underlyingFinancialInstrument`.

Since version 3 of the API the tradable instrument universe also includes foreign exchange, FX forwards and swaps, ETDs (exchange traded derivatives), digital assets (cryptocurrencies) and, to some extent, trading strategies (such as algo trades and structured products). These additional properties were introduced to support them.

## Order, Allocation and Legs

### Order

An order in financial trading is an instruction from an investor to a broker or exchange to buy or sell a financial instrument under specified conditions. Since version 3 OpenWealth supports multi-leg orders, so the order entity mainly holds general properties such as the execution type, the time in force and the identification. The order leg defines the instruments, the quantity and the prices.

An order has two identifiers. The instructing party sets `clientReference`, and the confirming party assigns `id`. The required properties of an order are `clientReference`, `executionType`, `timeInForce` and `legList`.

`executionType` defines how the order is executed:

| Execution type | Meaning | Required on the order leg |
| --- | --- | --- |
| `market` | Execute at the market price | |
| `limit` | Execute at the limit price or better | `limitPrice` |
| `stop` | A stop order, triggered at the stop price | `stopPrice` |
| `stopLimit` | A stop order that becomes a limit order at the stop price | `stopPrice` and `limitPrice` |

`timeInForce` defines how long the order remains in effect:

| Time in force | The order |
| --- | --- |
| `day` | Expires at the end of the trading day on which it was entered, if not executed |
| `goodTillCancel` | Remains in effect until it is executed or cancelled |
| `goodTillDate` | Remains valid until the time given in `expiryDateTime` |
| `goodForTime` | Remains active for the number of seconds given in `exposureDuration`, and then expires |
| `goodForMonth` | Remains valid until the end of the last trading day of the current month |
| `immediateOrCancel` | Is executed immediately, in whole or in part, and any remaining quantity is cancelled |
| `fillOrKill` | Is executed immediately in its entirety, or otherwise cancelled |
| `atTheOpening` | Is executed at the opening of the market, and anything not executed then is cancelled |
| `atTheClose` | Is executed around the closing price, without being held to that price |
| `atCrossing` | Is valid only during crossing (auction) phases |
| `goodTillCrossing` | Is cancelled before the market enters an auction or crossing phase |
| `goodThroughCrossing` | Is valid up to and including a crossing phase |
| `goodForAuction` | Is valid for an auction initiated by a trading firm |

An order can also carry a `quoteId` to trade on a quote, a `requestedPlaceOfTrade`, and a `traderInstruction` with parameters for algorithmic execution. `orderPlacer` names the entity transmitting the order and `decisionMaker` names the party authorized to make the investment decision.

### Order leg

A leg defines what is traded. A single-instrument order has one leg, where the base instrument is the instrument being bought or sold and the quote instrument is the currency paid or received. A swap must have exactly two legs, with the near leg first and the far leg second. Other multi-leg orders have one leg per instrument involved.

The required properties of a leg are:

- `index`, which uniquely identifies the leg in the order, so that allocation legs and executions can refer to it
- `side`, the side the ordering party takes, always in relation to the base instrument: `buy`, `sell`, `subscribe` or `redeem`
- `baseInstrument` and `quoteInstrument`
- `quantity` and `quantityType`, where the type is `unit`, `faceAmount`, `amortisedValue` or `digitalTokenUnit`
- `unitReference`, the instrument the quantity refers to: `baseInstrument` (the default) or `quoteInstrument`

Prices are expressed according to `priceType`. With `actual` a price is an amount of the quote instrument per unit of the base instrument. With `percentage` it is a percentage of the nominal value of the base instrument, as is common for bonds.

Legs can also state a `settlementDate`, which is relevant for forwards and swaps among others, and a `positionEffect` (`open`, `close`, `rolled` or `fifo`). The confirming party reports progress in `executedQuantity` and `cancelledQuantity`.

### Allocation

An allocation assigns a part of an order to the accounts it is booked to. An order with several allocations is a bulk order: one order placed in the market on behalf of several clients.

An allocation consists of allocation legs. Each allocation leg refers to an order leg through `orderLegIndex` and states the requested `quantity` with its `quantityType`, the `debitAccountId` and the `creditAccountId`. When buying a security, for example, the cash account is debited and the safekeeping account is credited. In a swap, one allocation holds a leg for each order leg, and the debit and credit accounts are reversed on the far leg.

Pre-trade checks can fail for individual clients in a bulk order. By default the whole order is then rejected. If `bestEffortExecution` is `true`, the failed allocations are excluded before placement and the total quantity of the order is reduced accordingly. These allocations are marked with `cancelled`.

As the order progresses the confirming party fills in the read-only properties of the allocation leg: `executedQuantity`, `cancelledQuantity`, `averagePrice` with `averagePriceType`, and the `executionAllocationList` described under [Execution](#execution).

**Entity relationships of an order with allocations and legs**

```mermaid
erDiagram
    Order ||--|{ OrderLeg : legList
    Order ||--o{ Allocation : allocationList
    OrderLeg }o--|| FinancialInstrument : baseInstrument
    OrderLeg }o--|| FinancialInstrument : quoteInstrument
    Allocation ||--|{ AllocationLeg : legList
    OrderLeg ||--o{ AllocationLeg : orderLegIndex
    Account ||--o{ AllocationLeg : debitAccountId
    Account ||--o{ AllocationLeg : creditAccountId
    Order {
        string id
        string clientReference
        enum executionType
        enum timeInForce
        boolean bestEffortExecution
        string quoteId
        object[] legList
        object[] allocationList
        enum status
    }
    OrderLeg {
        int index "Integer uniquely identifying the order leg within the order"
        enum side "Side taken by a party on an order, in relation to the base instrument"
        number quantity
        enum quantityType
        object baseInstrument "Instrument subject to sale or purchase"
        object quoteInstrument "Instrument (i.e. currency) paid or received in exchange for the baseInstrument"
        enum unitReference "Indicates whether the quantity is expressed in base or quote instrument"
        number limitPrice
        number stopPrice
        enum priceType
    }
    Allocation {
        string id
        string orderId
        object[] legList
        boolean cancelled "True if cancelled in a best effort execution order"
    }
    AllocationLeg {
        int orderLegIndex
        string creditAccountId
        string debitAccountId
        number quantity
        enum quantityType
        number executedQuantity "as confirmed by custody"
        number cancelledQuantity "as confirmed by custody"
        number averagePrice "as confirmed by custody"
        enum averagePriceType
        object[] executionAllocationList
    }
    Account {
        string id
        enum type
        string number
        string iban
        string referenceCurrency
    }
    FinancialInstrument {
        object identification
        string name
    }
```

## Order status

The `status` of an order shows where it is in its life cycle, and `GET /orders/{orderId}/states` returns the history with a timestamp for each status. The three diagrams below show the paths an order can take, and the table after them describes each status.

**Normal flow**

```mermaid
stateDiagram-v2
    direction LR
    [*] --> acknowledged: POST /orders
    acknowledged --> accepted
    accepted --> placed
    accepted --> customerRelease
    customerRelease --> placed
    placed --> placed
    placed --> partiallyFilled
    placed --> filled
    partiallyFilled --> partiallyFilled
    partiallyFilled --> filled
    filled --> executed
    executed --> [*]
```

**Rejection and expiry**

```mermaid
stateDiagram-v2
    direction LR
    state "acknowledged or accepted" as notReleased
    state "placed or partiallyFilled" as atMarket
    notReleased --> rejected
    customerRelease --> rejected
    customerRelease --> expired
    atMarket --> marketRejected
    atMarket --> marketExpired
    marketRejected --> rejected: no fills
    marketRejected --> partiallyRejected: partial fills
    marketExpired --> expired: no fills
    marketExpired --> partiallyExpired: partial fills
```

**Cancellation**

```mermaid
stateDiagram-v2
    direction LR
    state "acknowledged, accepted or customerRelease" as notPlaced
    state "placed or partiallyFilled" as atMarket
    notPlaced --> cancelled
    notPlaced --> pendingCancel
    atMarket --> pendingCancel
    pendingCancel --> notPlaced: not possible
    pendingCancel --> atMarket: not possible
    pendingCancel --> cancelled: not yet placed
    pendingCancel --> marketCancelled: confirmed by market
    marketCancelled --> cancelled: no fills
    marketCancelled --> partiallyCancelled: partial fills
```

| Status | Meaning | Next statuses |
| --- | --- | --- |
| `acknowledged` | The order was received and is correct in form and format. Pre-trade checks have not run yet. | `accepted`, `rejected`, `cancelled`, `pendingCancel` |
| `accepted` | The order and its allocations passed the pre-trade checks. The order has not been sent to the market yet and can stay in this status for a longer time, for example when it was entered after the market closed. | `customerRelease`, `placed`, `rejected`, `cancelled`, `pendingCancel` |
| `customerRelease` | The customer has to confirm the order, for example with two-factor authentication, before it can be placed. | `placed`, `rejected`, `expired`, `cancelled`, `pendingCancel` |
| `placed` | The order was placed at the market or with another counterparty. This status repeats if the confirming party adjusts the placed order, for example through a manual intervention. | `placed`, `partiallyFilled`, `filled`, `marketRejected`, `marketExpired`, `pendingCancel` |
| `partiallyFilled` | Part of the order has been executed. This status repeats when further partial executions happen or when fills are allocated to clients. | `partiallyFilled`, `filled`, `marketRejected`, `marketExpired`, `pendingCancel` |
| `filled` | The order has been completely executed, but the fills are not yet confirmed as allocated. | `executed` |
| `pendingCancel` | The order is flagged for cancellation, which has not been processed or confirmed yet. If the cancellation is not possible, the order returns to its previous status. | `cancelled`, `marketCancelled`, `acknowledged`, `accepted`, `customerRelease`, `placed`, `partiallyFilled` |
| `marketCancelled` | The market confirmed the cancellation of the outstanding quantity. Any earlier fills remain. | `cancelled`, `partiallyCancelled` |
| `marketRejected` | The market, a broker or a counterparty rejected the order after it was placed. | `rejected`, `partiallyRejected` |
| `marketExpired` | The order expired at the market. | `expired`, `partiallyExpired` |
| `executed` | The completely filled order has been allocated to the clients and is confirmed as executed. | Final |
| `cancelled` | The order had no executions and is confirmed as cancelled. | Final |
| `partiallyCancelled` | The order was cancelled after partial executions, which have been allocated to the clients. | Final |
| `rejected` | The order had no executions and is confirmed as rejected. | Final |
| `partiallyRejected` | The order was rejected after partial executions, which have been allocated to the clients. | Final |
| `expired` | The order had no executions and is confirmed as expired. | Final |
| `partiallyExpired` | The order expired after partial executions, which have been allocated to the clients. | Final |
| `restated` | Not defined yet and not part of the flow above. | |

Some rules apply to these transitions:

- **Filled orders:** an order that is completed through partial fills must pass through `filled` before it can become `executed`. A completely filled order can no longer be cancelled.
- **Cancellation:** `POST /orders/{orderId}/actions/cancel` requests the cancellation. An order that was not yet placed at the market moves straight to `cancelled`, or to `pendingCancel` if that is not possible. A placed order moves to `pendingCancel` until the market has answered.
- **Rejection:** a rejected order is final. To submit a corrected order, use a new `clientReference`. An order can be rejected before reaching the market, for example by a pre-trade check, by the customer during `customerRelease`, or because of a wrong tick size.
- **Customer release:** an order in `customerRelease` expires if the customer does not release it in time.

### Cancellation and rejection reasons

The confirming party explains a cancellation or rejection in the `cancellationOrRejectionReasonList` of the order. Each entry has a `code`, an optional human readable `details` text and a list of `affectedProperties`.

| Reason code | Meaning |
| --- | --- |
| `invalidListing` | Issue with the listing, for example the base and quote instrument pair is not available on the market |
| `invalidProperties` | A property or combination of properties is not valid, for example a limit order without a limit price |
| `invalidInstrument` | A base or quote instrument is not valid, for example an invalid ISIN |
| `invalidAccount` | A credit or debit account is not valid |
| `invalidAllocation` | Issue with a particular allocation, for example an invalid allocated quantity |
| `other` | Any other reason |

An affected property states the JSONPath of the property in `propertyPath` and the type of issue in `code`:

| Property code | Meaning |
| --- | --- |
| `invalid` | The property is invalid |
| `required` | The property is required |
| `notEmpty` | The property must not be empty |
| `notAllowed` | The value is not allowed |
| `insufficientQuantity` | The value implies an insufficient quantity or holding, typically for an instrument in combination with an account |
| `insufficientBuyingPower` | The value implies insufficient buying power, typically for an account |
| `notFound` | The value was not found |
| `notSupported` | The value is not supported |
| `other` | Any other reason |

## Quote and Legs

A quote is a price offered by the confirming party for one or more legs, requested with `POST /quotes`. The `type` of the quote states what it can be used for:

- An `indicative` quote informs about the market and does not lead directly to a trade.
- A `tradable` quote is a price to trade on. An order refers to it through its `quoteId`.

The quote request states the `type` and the `legList`. A quote leg has the same required properties as an order leg, except for `index`, because quote legs are not referred to individually. The response adds the read-only `id`, `creationDateTime` and `expiryDateTime` of the quote and the `price` and `priceType` of each leg.

The customer can influence the offered price, so a request can also state `customerIds`, depending on the custodian. If several customers are given, a common practice is to return the maximum or minimum quote among them.

**Entity relationships of a quote**

```mermaid
erDiagram
    Quote ||--|{ QuoteLeg : legList
    Quote }o--o{ Customer : customerIds
    Order }o--o| Quote : quoteId
    QuoteLeg }o--|| FinancialInstrument : baseInstrument
    QuoteLeg }o--|| FinancialInstrument : quoteInstrument
    Quote {
        string id
        enum type "indicative, tradable"
        dateTime creationDateTime
        dateTime expiryDateTime
        string[] customerIds "The customer(s) may impact the offered price"
        object[] legList
    }
    QuoteLeg {
        enum side "Side taken by a party, in relation to the base instrument"
        number quantity
        enum quantityType
        object baseInstrument "Instrument subject to sale or purchase"
        object quoteInstrument "Instrument (i.e. currency) paid or received in exchange for the baseInstrument"
        enum unitReference "Indicates whether the quantity is expressed in base or quote instrument"
        date settlementDate
        number price
        enum priceType
    }
    Order {
        string id
        string quoteId
    }
    Customer {
        string id
        string number
    }
    FinancialInstrument {
        object identification
        string name
    }
```

## Execution

An execution is a single trade in the market for one order leg, reported by the confirming party. An order leg can have several executions, each with its own `quantity`, `price`, `executionDateTime` and `placeOfTrade`. `orderLegIndex` refers to the order leg, and `reference` holds the reference of the executed trade.

An execution allocation describes how executed quantities are assigned to an allocation leg. It states the allocated `quantity` and its `price`, and refers to the contributing executions through `executionIds`. An allocation leg can have several execution allocations, for example when it was filled at different prices.

The execution allocation also carries the outcome of the booking:

- `billingDetails` holds the amounts of the trade, such as `grossTradeAmount` and `settlementAmount`, as well as taxes and fees.
- `transactionId` identifies the transaction booked for the allocated execution.
- `bookingDate` and `valueDate` state when it was booked and from when the cash amount has economic effect, if applicable.

**Entity relationships of an execution**

```mermaid
erDiagram
    Order ||--o{ Execution : orderId
    OrderLeg ||--o{ Execution : orderLegIndex
    AllocationLeg ||--o{ ExecutionAllocation : executionAllocationList
    Execution }|--o{ ExecutionAllocation : executionIds
    Execution {
        string id
        string orderId
        int orderLegIndex
        string reference
        number quantity
        enum quantityType
        number price
        enum priceType
        dateTime executionDateTime
        object placeOfTrade
    }
    ExecutionAllocation {
        number quantity "allocated quantity"
        number price "price of the particular allocation"
        enum priceType
        string[] executionIds "ids of execution that were allocated"
        object billingDetails "amounts, taxes and fees"
        string transactionId "id of the booked/confirmed custody transaction"
        date bookingDate
        date valueDate
    }
```

## Event Subscription and Notification

An event subscription tells the confirming party which events the subscriber wants to be informed about, and where to send them. It states the `eventTypes` and a `callbackUrl`.

| Event type | Meaning |
| --- | --- |
| `heartbeat` | Checks whether the receiving server is responsive |
| `order:doneForDay` | The order is not filled or only partially filled, and no further executions will follow on this trading day |
| `order:statusUpdated` | The status of the order has changed |

An event notification reports one event. It is pushed to the `callbackUrl`, as specified in the [webhook API](../webhookAPI.yaml), and can also be retrieved through the subscription. A notification does not contain the affected order. Its `resourceLink` points to the resource that triggered the event, which the subscriber can then query for the full details.

**Entity relationships of an event subscription**

```mermaid
erDiagram
    EventSubscription ||--o{ EventNotification : eventSubscriptionId
    EventNotification }o--o| Order : resourceLink
    EventSubscription {
        string id
        enum[] eventTypes
        string callbackUrl
    }
    EventNotification {
        string id
        string version
        enum eventType
        string eventSubscriptionId
        string resourceLink
        dateTime creationDateTime
    }
    Order {
        string id
        enum status
    }
```
