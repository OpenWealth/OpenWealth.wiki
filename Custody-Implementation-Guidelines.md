The strengths of an OpenAPI specification lies in the definition of manner of interaction of two interacting parties, in particular the definition of a set of URLs and associated parameters for the communication as well as the structural definition of the data contract - schema and semantics, such as enumerations and terminologies.
Ensuring consistency of the content however is hard to achieve by the the OpenAPI definition.
In order to achieve a maximal data quality and straight through process rate between the participant, we try to define a set of principles that encourages participants to increase data quality and common understanding of financial instruments, business events and their models.

In addition to specifying the the OpenWealth interface in a machine readable format (i.e. OpenApi spec), OpenWealth strives for a common understanding of positions and business events. OpenWealth considers the common modeling of business events as important as the structural specification for an essential gain of interoperability and reduction of implementation costs.

For this purpose a number of guidelines and principles have been elaborated:

## Positions

TBD

## Transactions

- **Bottom up consistency of the movements in the ledger**

The smallest unit of a transaction is the movement. It consists of a change in unit/amount of a particular financial instrument associated to an account. The movements in a transaction sum up to the net booking amount (posting amount for cash) of the particular instrument and account and the historic sum of units up to a particular date aggregate to the holdings from the position statement of the same date.

- **No duplicate movements in separate statements**

The same movement shall not be repeated in another transaction statement (for example in the closing statement if already present in the opening)

- **Business event oriented modeling**

All movements that result from a business event shall be contained in the same transaction statement, i.e. for a purchase of a stock: credit of stock units and dedit of the cash gross and fee amounts.

- **Minimization of redundancies**

Redundant information shall be minimized. For example the closing of a contract does not need to be sent if the expiry date is set at opening.

- **Transaction date consistency**

A transaction statement must only be sent at one particular date, the transaction date. The transaction date should not be confused with the booking date, the value date or trade date. As it may have the same value the transaction date is the date when the resource is exposed in the API and is therefore immutable. Also if booking date or trade date may be corrected the transaction should still be exposed for the same date parameter. If amendments are made on a transaction at a later date, the transaction must be subject to the amendments log at the date of amendment (TBD).

- **Transaction date vs movement date**

The transaction date is the date of transaction entity - the relevant date for filtering by parameter in the relevant API endpoints. This date may differ from trade date, settlement date, and movement date of associated movements, yet often the are equal. The movement date is set on each movement associated to the transaction and is understood as the date when the movement was confirmed in the custodians ledger, typically corresponds with the booking date (or posting date) by the bank.
