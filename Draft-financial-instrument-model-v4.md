The growing multi asset class requirements have led to the introduction of a more complex data model for the financial instruments.
In particular OTC contracts (fx and money market) and swaps (IRS, TRS, CDS) and now credits, structured products & digital assets require a very specific set of properties for the given case.
This made us introduce a polymorphic bahaviour - usage of a discriminator value - which determins what schema to use for the given context. This was first introduced in the API v3. The v4 for now has let us to a more complete asset class coverage and therefore motivated us to clean up the structures and groupings.
Furthermore the technical requirement of many code generators to ensure uniqueness of schema selection by properties (no ambiguity allowed) forces us to introduce unique properties per sub-schema.

The new financial instrument types enumeration which acts as discriminator contains the following values with unique property:

- cash
  - currency
- bond
  - bondType ()
- equity
  - equityType (common, preferred, convertible, )
- fund
  - fundType (mutual, hedge, real estate, etf, pension, fund of funds, private equity, undefined)
- index
  - indexType ()
- option
  - optionType (call, put)
- future
  - futureType ()
- moneyMarket
  - moneyMarketType (fixedLoan, fixedDeposit, callableLoan, callDeposit, undefined)
- fxContract
  - fxContractType (forward, swap, option?)
- privateDebt
  - privateDebtType (credit, mortgage, etc)
- swap
  - swapType (IRS, TRS, CDS, CCS etc.)
- structured products
  - structuredProductType ()
- commodities
  - commodityType (Energy, Agriculture, IndustrialMetal, SoftCommodity, Environmental, PreciousMetal)
    - Properties: Ticker/ID; UnitOfMeasure; Quantity; Currency; Location/DeliveryPoint; Grade/Purity; SettlementDate; ValuationCurveRef; Counterparty; CollateralRules.
- interestRates


## Bonds

Common subclassification of bonds
Below is a practical taxonomy you can use in a portfolio model. It combines widely used market classifications (issuer, credit, tenor, structure) with operational tags useful for pricing, risk and lifecycle management.

1. By issuer / sector
- Government (sovereign, central govt)
-G overnment-related (supranational, agencies)
- Municipal (local, regional)
- Corporate (investment grade, high yield)
- Structured (ABS, MBS, covered).

2. By creditworthiness / risk
- Investment Grade
- High Yield (Junk)
- Unrated / Private Rating bands or internal PD/LGD buckets drive pricing and capital rules.

3. By maturity / tenor
- Short Term (<1 year)
- Medium Term (1–5 years)
- Long Term (>5 years)
- Perpetual / Undated Tenor matters for duration, roll risk and liquidity classification.

4. By coupon / interest features
- Fixed Coupon
- Floating Rate (FRN)
- Zero Coupon
- Step-up / Step-down
- Inflation-linked (linkers) Coupon type determines cashflow modeling and hedging approach.

5. By structure / payoff complexity
- Plain Vanilla (bullet, amortising)
- Callable / Putable (issuer or holder options)
- Convertible / Equity-linked
- Indexed / Structured (range accruals, autocalls) Structural features require optionality models and OAS frameworks.

6. By collateral / security
- Secured (mortgage-backed, covered)
- Unsecured
- Senior / Subordinated / Mezzanine Collateral and subordination affect recovery assumptions and loss severity.

7. By market / liquidity
- Public (listed)
- Private / OTC (club deals, bilateral loans securitised) Liquidity classification informs valuation discounts and settlement processes.

8. By currency / settlement
- Domestic currency
- Foreign currency
- Multi-currency / FX linked Currency drives FX risk, funding decisions and accounting treatment.

9. By tax / regulatory status
- Tax-exempt (municipal)
- Taxable
- Regulatory eligible (HQLA, repo-eligible) Useful for net-of-tax returns and regulatory reporting.


## Equities

Share Type | Description | Key Features
-- | -- | --
Common Shares | Standard equity ownership | Voting rights, variable dividends, residual claim in liquidation
Preferred Shares | Hybrid between equity and debt | Fixed dividends, priority over common shares, usually no voting rights
Convertible Preferred | Preferred shares with conversion option | Can convert into common shares under defined terms
Dual-Class Shares | Multiple classes with different voting rights | Class A/B structures, often used to retain control (e.g., tech founders)
Restricted Shares | Subject to vesting or transfer limits | Often issued to employees or insiders
Depositary Receipts (ADR/GDR) | Foreign shares traded locally | Represent ownership in foreign companies, may have limited rights
Tracking Stocks | Linked to a specific division or asset | Reflect performance of a business unit, not full company ownership


## Private Debt

Subtype | Description
-- | --
Direct Lending | Bilateral loans to mid-sized or large corporates, often senior secured
Mortgages | Residential or commercial real estate loans, often with collateral
Consumer Loans | Unsecured or secured loans to individuals (e.g., installment loans, auto loans)
Trade Finance | Short-term lending for import/export transactions (e.g., receivables, letters of credit)
Asset-Backed Lending | Loans secured by specific assets (e.g., equipment, inventory)
Mezzanine Debt | Subordinated debt with equity-like features (e.g., warrants)
Bridge Loans | Short-term financing to cover liquidity gaps or pre-refinancing
Fiduciary Placements | Client-directed lending via fiduciary structures, often cross-border
Call Money Lending | Short-term, callable interbank or client-directed placements
Syndicated Loans | Loans shared among multiple lenders, often with a lead arranger
Distressed Debt | Lending to or acquiring debt of financially troubled borrowers
Real Estate Debt | Lending secured by property, often structured as senior/junior tranches

## Funds

Common fund subtypes
1. Mutual Funds
- Equity Funds: Invest in stocks; can be growth, value, sector-specific, or market-cap focused.
- Bond Funds: Invest in fixed-income securities; includes government, corporate, and municipal bonds.
- Balanced Funds: Mix of stocks and bonds for moderate risk and return.
- Money Market Funds: Invest in short-term debt; low risk and high liquidity.
- Index Funds: Track a market index (e.g., S&P 500); passive management.

2. Exchange-Traded Funds (ETFs)
- Equity ETFs: Track stock indices or sectors.
- Bond ETFs: Track fixed-income benchmarks.
- Commodity ETFs: Invest in physical commodities or futures.
- Thematic ETFs: Focus on trends like AI, clean energy, or ESG.
- Inverse/Leveraged ETFs: Use derivatives to amplify or reverse index exposure.

3. Hedge Funds
- Long/Short Equity: Buy undervalued and short overvalued stocks.
- Global Macro: Bet on macroeconomic trends across asset classes.
- Event-Driven: Focus on mergers, bankruptcies, or restructurings.
- Quantitative: Algorithmic and statistical trading strategies.

4. Private Equity Funds
- Venture Capital: Invest in early-stage startups.
- Buyout Funds: Acquire and restructure mature companies.
- Growth Equity: Invest in expanding businesses with proven models.
- Distressed Assets: Target undervalued or troubled companies.

5. Real Estate Funds
- REITs (Real Estate Investment Trusts): Publicly traded property portfolios.
- Private Real Estate Funds: Direct investment in commercial or residential properties.
- Mortgage Funds: Invest in mortgage-backed securities or direct lending.

## Money Market:

Fixed Deposit | Client places funds for a fixed term at a fixed rate
-- | --
Fixed Loan | Bank lends funds for a fixed term at a fixed rate
Callable Deposit | Client can withdraw funds with notice; interest accrues daily
Callable Loan | Bank can recall funds lent to counterparties with notice
Call Money | Overnight or on-demand interbank lending
Notice Deposit | Requires advance notice before withdrawal (e.g., 7-day, 30-day)
Treasury Bill | Short-term government debt, often included in broader money market portfolios
Commercial Paper | Unsecured short-term corporate debt
Repurchase Agreement (Repo) | Collateralized short-term borrowing/lending with securities as collateral


## Swaps

Common model to cover IRS, TRS, CDS, CCS, 

```mermaid
erDiagram
    INSTRUMENT ||--|| LEG : places
    LEG ||--|| SWAP : payLeg
    LEG ||--|| SWAP : receiveLeg
    INSTRUMENT {
        string id
        string name
        enum type "equity, bond, interest, credit, etc"
    }
    LEG {
        object notional "Currency Amount"
        enum settlementType
        object instrument
    }
    SWAP {
        string id
        enum type "swap"
        object payLeg
        object receiveLeg
        date tradeDate
        date maturity
    }
```
