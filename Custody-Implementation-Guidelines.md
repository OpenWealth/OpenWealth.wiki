OpenAPI’s strength is in precisely defining how two parties interact: the URL surface, request parameters, and the structural data contract—schemas, enumerations, and terminologies. However, OpenAPI alone does not guarantee consistency or high data quality across participants. To maximize straight‑through processing and reduce friction, we define a set of principles that encourage consistent, high‑quality data and a shared understanding of financial instruments, business events, and their models.

Beyond publishing the OpenWealth interface as a machine‑readable OpenAPI specification, OpenWealth promotes a common semantic model for positions and business events. We consider shared business‑event modeling to be as important as structural schemas: it is essential for true interoperability and for lowering implementation and maintenance costs.

For this purpose a number of guidelines and principles have been elaborated:

## Positions

As described in the [data model article](custody-data-model#position) a position represents a specific quantity or number of units of a financial instrument held in an account. It contains the information required for valuation at a given date and time — for example, price, price type, and price currency. How positions are identified varies by core banking or securities‑accounting systems: some treat each acquired lot as a distinct position, while others identify a position by the combination of account, instrument identifier, exchange, and currency. OpenWealth requires every position to have a unique identifier, but custodians remain free to follow their own internal identification conventions. Principals include the following:

* For any given date the units held of a position must correspond to the sum of movements on this position given by the past transactions, respecting that the movementDate is less or equal to the given date.

* If a position ceases to be exposed in the list of positions at a given date (due to sale, maturity, expiry, exchange etc) a movement record representing this business event must be present, which 'books out' the position. This movement can possibly be part if a previous transaction, if at time of the transaction the movement on a future date was certain. This also applies to closing of OTC contracts etc.

* If a price of a position is corrected backwards in time (i.e. delayed fund valuation) this impacts the valuation of historic records. If historic records are available in the API they should from this moment on with the corrected price. Preferably the consumer is notified via notifications API about the change and can therefore fetch corrected values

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
