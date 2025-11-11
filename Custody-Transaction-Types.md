The transaction types categorize business events (Geschäftsvorfälle). A business event typically results in one or multiple movements - changes of holdings of a position. The transaction type determines restrictions on its content resulting in guidelines for the implementation of the data object (technical structure, mandatory and optional fields, consistency checks). A dividend payment for example consists of a triggering instrument, a gross movement (amount) of cash and a withholding or reclaimable tax movement. The typing of these partial movements is described by the movement type enumerator.

The transaction type should be used to determine the business event type in the sense that it describes an event such a purchase, a dividend payment etc. Such an event results in changes of wealth holding. The changes in holding quantity of certain instruments are called movements, such as security moves or cash moves. If a resulting cash move consists of multiple amounts such as taxes, fees and gross amounts, each of these will be listed as separate movement. In this case the type of movement determines the type of change in more detail than the transaction type associated to the transaction containing the movement. The default types for cash movements - 'cash' - and security and contract movements - 'asset' - should be used if the transaction type also determines the type of this particular movement.

For clarification of content we group the transaction types by business event group and capture the possible movement types per transaction type. However these groups are not reflected in the specification, they have an explanatory purpose only.

**Business event groups:**

| Name | Description |
| --- | --- |
| CashTransfer | Inflows and Outflows (external and internal) of cash |
| SecurityTransfer | Inflows and Outlfows (external and internal) of security |
| SecurityTrade | Exchange trades of securities and securitized assets |
| FX | Foreign Exchange related transactions |
| OtcBorrowingLending | Over-The-Counter borrowing and lending activities |
| CorporateAction | Events by a company, agreed by the board and authorized by shareholders, that cause material change to the company's securities resulting in movements of cash or securities |
| OtherOTC | Over-The-Counter contracts other than FX and borrowing and lending related |
| PreciousMetal | Transactions related to precious metal |

## Transaction types

| Enum | Description | Business event group | Possible contained movement types | Example |
| --- | --- | --- | --- | --- |
| accumulation | Funds related event in which the income (for example accumulation units) that accrues during an accounting period is retained within the fund instead of being paid away to investors. The retained income is nonetheless deemed to have been distributed to investors for tax purposes. | CorporateAction | cash, taxes, reinvestmentAmount| [Sample](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/003-fund-accumulation.json) |
| additionalPayment | Payment that is related to an OTC Contract without changing the principal amount, typically a fee or premium | OtherOTC | cash, premium, fees, taxes | [IRS](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/013-interest-rate-swap-additional-payment.json) |
| adjustNotional | Adjustment of the principal or notional value of the underlying asset in a contract | OtherOTC | cash, fees, taxes | |
| amortizationAnd- InterestPayment | Amortization and interest payment | OtcBorrowingLending | cash, interest, fees | [Sample](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/015-credit-amortisation-and-interest-payment.json) |
| assignment | Assignment (passive excercise - the option writer automatically fulfills his duties) of a an option  || asset, cash, fees, taxes| |
| assimilation | Assimilation of newly issued securities (for example after a capital increase) into the existing stock of securities | CorporateAction | asset, cash, fees, taxes | |
| bonus | Bonus or capitalisation issue. Security holders receive additional assets free of payment from the issuer, in proportion to their holding | CorporateAction | asset | |
| buy | Purchase of a security or financial instrument | SecurityTrade | cash, asset, accruedInterest, fees, taxes | [Bond](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/001-bond-buy.json) [Equity](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/002-equity-buy.json) [Equity incl. FX](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/002-equity-buy-with-fx.json) [Fund](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/003-fund-buy.json) [Option](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/006-option-put-buy-with-fx.json) [FX Option](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/010-fx-option-buy.json) |
| buyToClose | Buy to close involves buying back an asset previously sold short to close out a short position | SecurityTrade | cash, asset, accruedInterest, fees, taxes | |
| capitalIncrease | Capital increase | CorporateAction | cash, asset, fees, taxes | |
| closeContract | Closing of an over-the-counter contract | FX, OtcBorrowingLending, OtherOTC | cash, accruedInterest, interest, fees| [FX Forward](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/008-fx-forward-close-contract.json) [FX Swap](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/009-fx-swap-close-contract.json) [Fixed Deposit](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/012-fixed-deposit-close-contract.json) [Call Deposit](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/011-callable-deposit-close.json) [IRS](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/013-interest-rate-swap-close-contract.json) |
| conversionBondShare | Conversion bond into share | CorporateAction | asset, cash | |
| coupon | Interest payment distributed to holders of an interest bearing asset. | CorporateAction | cash, fees, taxes | [Example](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/001-bond-coupon.json) |
| creditEvent | An occurrence of credit derivative for which the issuer of one or several underlying securities is unable to fulfill its financial obligations (as defined in terms and conditions) | OtherOTC | cash, asset | |
| custodyFee | Custody Fee | CashTransfer | cash, taxes | |
| decreasePrincipal | Decrease of principal amount of a ledning or bowwowing contract | OtcBorrowingLending | cash | [Call Deposit](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/011-callable-deposit-decrease-principle.json) |
| deliveryFreeOfPayment | Security delivery free of payment | SecurityTransfer | asset | |
| deliveryVsPayment | Security delivery against payment | SecurityTrade | cash, asset, fees, taxes | |
| dividendCash | Distribution of cash to shareholders, in proportion to their equity holding. Ordinary dividends are recurring and regular. Shareholder must take cash and may be offered a choice of currency | CorporateAction | cash, fees, taxes | [Example](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/002-equity-cash-dividend-with-fx.json) |
| dividendChoice | Distribution of a dividend to shareholders with a choice of benefit to receive. Shareholders may choose to receive shares or cash. To be distinguished from dividendReinvestment as the company creates new share capital in exchange for the dividend rather than investing the dividend in the market. | CorporateAction | cash, fees, taxes | |
| dividendReinvestment | Dividend payment where holders can keep cash or have the cash reinvested in the market by the issuer into additional shares in the issuing company. To be distinguished from dividendOption as the company invests the dividend in the market rather than creating new share capital in exchange for the dividend. | CorporateAction  | cash, asset, fees, taxes | |
| dividendStock | Dividend paid to shareholders in the form of equities of the issuing corporation | CorporateAction | asset | |
| exercise | Exercise (initiated by the holder) of a right, an option or warrant || asset, cash, fees, taxes| |
| expiration | Expiration of a security - contract, right, an option or warrant || asset | |
| finalLiquidationPayment | Final liquidation payment under expiration of the old security | CorporateAction |  cash, fees | |
| fees | Fee payment | CashTransfer | cash, fees | |
| fxSpot | Foreign exchange spot transaction | FX | cash | [Example](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/000-fx-spot.json) |
| finalLiquidationPayment | A distribution of cash, assets or both. Debt may be paid in order of priority based on preferred claims to assets specified by the security. | CorporateAction | asset, cash, fees, taxes | |
| increasePrincipal | Increase of principal amount of a borrowing or lending contract | OtcBorrowingLending | cash | |
| inflowCash | Incoming payments related to cash account. | CashTransfer | cash | [Example](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/000-cash-inflow.json) |
| instrumentExchange | Exchange of securities, typically a debit of one asset in exchange of a credit of another. This also includes receive and deliver security from/to fund | CorporateAction | asset | |
| interestPayment | Interest payment | CashTransfer | cash, fees, taxes | [IRS](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/013-interest-rate-swap-interest-payment.json) |
| internalTransfer | Account Transfer within the same client/bank | CashTransfer | cash | |
| liquidationPayment | A distribution of cash, assets or both. Debt may be paid in order of priority based on preferred claims to assets specified by the security. | CorporateAction | asset, cash, fees, taxes | |
| merger | Exchange of outstanding securities, initiated by the issuer which may include options, as the result of two or more companies combining assets, that is, an external, third party company. Cash payments may accompany share exchange. | CorporateAction | asset | |
| openContract | Opening of an OTC contract | FX, OtcBorrowingLending, OtherOTC | cash, asset, fees, premium | [FX Forward](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/008-fx-forward-open-contract.json) [FX Swap](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/009-fx-swap-open-contract.json) [Fixed Deposit](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/012-fixed-deposit-open-contract.json) [Call Deposit](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/011-callable-deposit-open.json) [IRS](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/013-interest-rate-swap-open-contract.json) [TRS](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/014-total-return-swap-open-contract.json) |
| other | Other transaction type not covered by enum || all movementTypes possible | |
| outflowCash | Outgoing payments related to cash account. This covers for example the payment of bills, account transfers across banks, card payments, cash withdrawals, standing orders across clients/banks, “LSV” | CashTransfer | cash | |
| premium | This corporate event pays shareholders an amount in cash issued from the shares premium reserve. It is similar to a dividend but with different tax implications | CorporateAction | cash, fees, taxes | |
| prepaymentSubstitution | Prepayment substitution - conversion of fund subscription to real fund shares | CorporateAction | asset, fees, taxes | |
| receiveFreeOfPayment | Receive of security free of payment | Security transfer | asset | |
| receiveVsPayment | Receive of security against payment | SecurityTrade | cash, asset, fees, taxes | |
| redemption | The redemption of an entire issue outstanding of securities, for example, bonds, preferred equity, funds, by the issuer or its agent, for example, asset manager, at final maturity. | CorporateAction | cash, asset, fees, taxes | [Bond](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/001-bond-maturity.json) |
| redemptionPartial | Partial redemption | CorporateAction | cash, asset, fees, taxes | |
| redemptionPrior | Redemption prior to maturity | CorporateAction | cash, asset, fees, taxes | |
| reductionOfNominal | Reduction of nominal | CorporateAction | cash, asset, fees, taxes | |
| resetPayment | Net payment of the accrued interest of the swapped legs of an interest rate swap | OtherOTC | cash | |
| rightDistribution | Right distribution (e.g. subscription rights related to a capital increase or in case of a dividend with the choice between stock/cash) | CorporateAction | asset | |
| sell | Sale of a security or financial instrument | SecurityTrade | cash, asset, accruedInterest, fees, taxes | |
| sellToOpen | Sell to open refers to instances in which an option investor initiates, or opens, an option trade by selling or establishing a short position in an option | SecurityTrade | cash, asset, accruedInterest, fees, taxes | |
| spinOff | A distribution of securities issued by another company. The distributed securities may either be of a newly created or of an existing company. For example, spin-off, demerger, unbundling, divestment. | CorporateAction | asset | |
| stockSplit | Increase in a corporation's number of outstanding equities without any change in the shareholder's equity or the aggregate market value at the time of the split. Equity price and nominal value are reduced accordingly. | CorporateAction | asset | |
| subscription | Prepayment to purchase e.g. a mutual or hedge fund with infrequent NAV calculation | SecurityTrade | cash, asset, fees, taxes | [Fund](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/003-fund-subscription.json) |
| taxCorrections | Correction of tax payment | CashTransfer | cash | |
| taxes | General tax payment | CashTransfer | cash | |
| transferMetalPhysical | TBD | || |
| unwind | Closing of an open OTC contract prior to the agreed expiration. This may involve payments of accrued interests, fees and the closing of the contract | OtherOTC | cash, asset, fees| [IRS](https://github.com/OpenWealth/OpenWealth/blob/main/src/custody/components/examples/transactions/013-interest-rate-swap-unwind.json) |
| variationMargin | Variation margin payment on for example a future | CorporateAction | cash, fees, taxes | |

## Movement types

| Enum | Description |
| --- | --- |
| accruedInterest | Accrued Interest |
| additionalWithholdingTax | Additional Withholding Tax |
| asset | Default type for securities and contracts |
| brokerageFee | Brokerage Fee charged by the exchange |
| capitalGainTax | Capital Gain Tax |
| cash | Default type for a cash amount |
| commission | Commission |
| custodyFee | Custody Fee |
| exchangeFee | Exchange Fee |
| financialTransactionTax | Financial Transaction Tax |
| interest | Interest |
| managementFee | Management Fee |
| otherFee | Other Fee |
| other | Other |
| otherTax | Other Tax |
| premium | Premium amount |
| reclaimableTax | Reclaimable Tax |
| reinvestmentAmount | Reinvestment Amount |
| stampDuty | Stamp Duty |
| thirdPartyFee | Third Party Fee |
| transactionFee | Transaction Fee charged by the custodian |
| valueAddedTax | Value Added Tax |
| withholdingTax | Withholding Tax |