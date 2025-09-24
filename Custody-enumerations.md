The main discriminators to categorize (bankable) data objects in the Custody API are:

- [Financial Instrument Types](https://github.com/OpenWealth/OpenWealth/wiki/Custody-Instrument-Types)
- [Transaction Types](https://github.com/OpenWealth/OpenWealth/wiki/custody-transaction-types)
- [Movement Types](https://github.com/OpenWealth/OpenWealth/wiki/custody-transaction-types#movement-types)

The financial instrument type characterizes a monetary contract, which confers a right or claim against some counterparty in the form of a payment, equity ownership or revenue, debt (bonds, loans, deposit accounts), currency (forex), or derivatives (futures, forwards, options, and swaps). The financial instrument type in particular determines the (mandatory and optional) properties to describe the asset and restricts the transaction types related to the instrument.

The transaction types categorize business events (Geschäftsvorfälle). A business event typically results in one or multiple movements - changes of holdings of a position. The transaction type determines restrictions on its content resulting in guidelines for the implementation of the data object (technical structure, mandatory and optional fields, consistency checks). A dividend payment for example typically consists of a triggering instrument, a gross movement (amount) of cash and a withholding or reclaimable tax movement. The typing of these partial movements is described by the movement type enumerator.