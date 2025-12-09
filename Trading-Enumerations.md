# Enumerations

This page contains the documentation of the most important enumerations used in the Trading API

- [Order Status](#order-status)
- [Event Types](#event-types)
- [Instrument Identification Types](#instrument-identification-types)
- [Execution Types](#execution-types)
- [Time In Force](#time-in-force)
- [Cancellation and Rejection Reasons](#cancellation-and-rejection-reasons)

## Order Status

 Enum | Description |
| --- | --- |
| accepted | The order including allocations has been validated as the service provider has run its (pre-)trade checks against rules, restrictions and other constraints. The order may remain in this state for a longer time, for example, if the order is placed after closure of the market, it may stay inside the service provider’s system until the market opens and the order is placed at the market. Note that the order has not yet been sent to the market. |
| acknowledged | The order has been submitted successfully to the service provider and is confirmed to be syntactically correct (i.e. correct in form and format). Note that the service provider has not yet accepted the order to be placed at the market as no (pre-)trade checks have been run yet. |
| cancelled | The order had no executions (no fills) and is confirmed to be cancelled. This is a terminal state. |
| customerRelease | Before the accepted order can be placed the customer may have to confirm the order (2FA, MFA). Until the confirmation to release the order happens the order stays in this state (except it is cancelled or it expires) |
| executed | The completely filled order has been allocated to the client(s) and is confirmed to be (fully) executed. This is a terminal state. |
| expired | The order had no executions (no fills) and is confirmed to be expired. This is a terminal state. |
| filled | The order has been fully executed. |
| marketCancelled | Market has accepted the cancellation of the outstanding amount of the order. |
| marketExpired | Expiry of the order at the placed exchange  |
| marketRejected | Market or broker side rejection of the order. |
| partiallyCancelled | The partially filled order has been allocated to the client(s) and is confirmed to be cancelled. Note that the cancelled order contains partial executions and their corresponding allocations. This is a terminal state. |
| partiallyExpired | The partially filled order has been allocated to the client(s) and is confirmed to be expired. This is a terminal state. |
| partiallyFilled | The order has been patially executed |
| partiallyRejected | The partially filled order has been allocated to the client(s) and is confirmed to be rejected. This is a terminal state. |
| pendingCancel | The order is flagged for cancellation and not successfully processed nor confirmed yet. Note that should the cancellation not be possible, the state of the order might return to its previous state. |
| placed | The order has been placed at the market (or at another counter party). |
| rejected | The order had no executions (no fills) and is confirmed to be rejected. This is a terminal state. |
| restated | TBD |


## Event Types

| Enum | Description |
| --- | --- |
| heartbeat | This event is sent to check if the receiving server is responsive. |
| order:doneForDay | Order not, or partially, filled; no further executions forthcoming for the trading day. |
| order:orderStatusUpdate | Status of the order has changed |
| order:pendingReplace | Order with an Order Cancel/Replace Request pending . This does not indicated that the order has been replaced. |
| order:replace | The replacement of the order has been successful. |
| order:restate | Sell-side adjustement of an order without the electronical request of the customer. This is used for orders and corporate actions, changes communicated verbally to the sellside either due to normal business practices or as an emergency measure when electronic systems are not available, repricing of orders by the sellside (such as making Sell Short orders compliant with uptick / downtick rules), or other reasons (Broker option). |
| order:suspend | Order has been placed in suspended state. |
| order:trade | Fill or partial fill on the order. |
| order:tradeCancel | A previously traded execution is deemed invalid. Trade Cancel applies at the execution level and is used to cancel an execution which has been reported in error. |
| order:tradeCorrect | Trade Correct applies at the execution level and is used to modify an incorrectly reported fill. |

## Instrument Identification Types

| Enum | Description |
| --- | --- |
| belgian | Identifier for Belgian securities. |
| bloomberg | Identifier of a security assigned by the Bloomberg organisation. |
| common | Identifier of securities issued in Luxembourg. The common code is a 9-digit code that replaces the CEDEL (Clearstream) and Euroclear codes. |
| cta | Identifier of a security assigned by the Consolidated Tape Association. |
| cusip | Committee on Uniform Securities and Identification Procedures (CUSIP). The standards body that created and maintains the securities classification system in the US. The CUSIP is composed of a 9-character number that uniquely identifies a particular security. Non-US securities have a similar number called the CINS number. |
| dutch | Identifier for Dutch securities. |
| isin | International Securities Identification Number (ISIN). A numbering system designed by the United Nation's International Organisation for Standardisation (ISO). The ISIN is composed of a 2-character prefix representing the country of issue, followed by the national security number (if one exists), and a check digit. Each country has a national numbering agency that assigns ISIN numbers for securities in that country. |
| otherProprietaryIdentification | Proprietary identification of the security assigned by an institution or organisation. |
| quick | Identifier of a security assigned by the Japanese QUICK identification scheme for financial instruments. |
| ric | Reuters Identification Code (RIC). A numbering system used within the Reuters system to identify instruments worldwide. The RIC contains an X-character market specific code (can be the CUSIP or EPIC codes) followed by a full stop, then the two-digit ISO country code, for example, IBM in UK is IBM.UK. |
| sedol | Stock Exchange Daily Official List (SEDOL) number. A code used by the London Stock Exchange to identify foreign stocks, especially those that aren't actively traded in the US and don't have a CUSIP number. |
| sicovam | Identifier for French securities assigned by the Societe Interprofessionnelle Pour La Compensation des Valeurs Mobilieres in France. The Sicovam is composed of 5-digits. |
| tickerSymbol | Letters that identify a stock traded on a stock exchange. The Ticker Symbol is a short and convenient way of identifying a stock, for example, RTR.L for Reuters quoted in London. |
| valoren | Identifier for Swiss securities assigned by Telekurs Financial, the Swiss numbering agency. |
| wertpapier | Wertpapier Kenn-nummer. A number issued in Germany by the Wertpapier Mitteilungen. The Wertpapier Kenn-nummer, sometimes called WPK, contains 6-digits, but no check digit. There are different ranges of numbers representing different classes of securities. |

## Execution Types

| Enum | Description |
| --- | --- |
| limit | The requested execution type is a limited order Therefore, a limitPrice needs to be indicated |
| market | The order should be executed at market price |
| stop | The requested execution type is a stop order Therefore, a stopPrice needs to be indicated |
| stopLimit | The requested execution type is a stopLimit order Therefore, a stopPrice and limitPrice need to be indicated |

## Time In Force

| Enum | Description |
| --- | --- |
| atCrossing | An order that is valid only during crossing (auction) phases |
| atTheClose | Indicated price is to be around the closing price, however, not held to the closing price |
| atTheOpening | A market or limit-price order to be executed at the opening of the stock or notat all; all or part of any order not executed at the opening is treated as canceled |
| day | A buy or sell order that, if not executed expires at the end of the trading day on which it was entered |
| fillOrKill | A market or limit-price order that is to be executed in its entirety as soon as it is represented in the Trading Crowd; if not so executed, the order is to be canceled. Not to be confused with Immediate or Cancel. |
| goodForAuction | An order that is valid for an auction initiated by a trading firm |
| goodForMonth | An order that is valid until the end of the current month, i.e. from the time of order submission until the end of the last trading day of the current month |
| goodForTime | Not used - The order remains valid for a specified time period |
| goodThroughCrossing | An order that is valid up till and including a crossing phase |
| goodTillCancel | An order to buy or sell that remains in effect until it is either executed or canceled; sometimes called an "open order" |
| goodTillCrossing | An order to buy or sell that is canceled prior to the market entering into an auction or crossing phase |
| goodTillDate | The order remains valid until the end of the specified date |
| immediateOrCancel | A market or limit-price order that is to be executed in whole or in part as soon as it is represented in the Trading Crowd; any portion not executed is to be canceled. Not to be confused with Fill or Kill. |

## Cancellation and Rejection Reasons

| Enum | Description |
| --- | --- |
| invalidListing | issue with listing, i.e. base/quote instrument pair are not available on market. |
| invalidProperties | a property or property combination is not valid, i.e. limit price missing for limit order. |
| invalidInstrument| an instrument (base or quote) is not valid, i.e. invalid ISIN. |
| invalidAccount | an account (credit or debit) is not valid, i.e. invalid IBAN. |
| invalidAllocation | an issue with a particular allocation, i.e. the allocated quantity is invalid. |
| other | Other reason |

## Cancellation and Rejection Reasons - affected property code enum (type of issue)

| Enum | Description |
| --- | --- |
| invalid | issue with listing, i.e. base/quote instrument pair are not available on market. |
| required | the referenced property is required |
| notEmpty | the referenced property must not be empty |
| notAllowed | the referenced value is not allowed |
| insufficientQuantity | insufficient quantity or holding implied by the given value (typically in context of instruments in combination with an accountId) |
| insufficientBuyingPower | insufficient buying power implied by the given value (typically in context of an accountId) |
| notFound | the referenced value is not found |
| notSupported | the referenced value is not supported |
| other | Other reason for error |



