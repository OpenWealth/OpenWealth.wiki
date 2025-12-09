Mappings of **OrderCancellationCode**:

| OrderCancellationCode | Remark | New Cancellation Type |
| -- | -- | -- |
| allocationInvalid | Split into multiple types | invalidAccount |
| cancelledByHub | Still needed or included in cencelledByOther? | other |
| cancelledByInstructingParty |  | other |
| cancelledByOther |  | other |
| cannotContainMarketIdentificationAndMarketDescription |  | invalidProperties |
| currencyNotSupportedForFinancialInstrument |  | invalidListing |
| displayQuantityNotImplemented | Removed, displayQuantity no longer exists |  |
| endOfLife |  | other |
| executionTypeInconsequential |  | other |
| executionTypeNotSupported |  | invalidProperties |
| expiryDateTimeInThePast |  | invalidProperties |
| expiryDateTimeMissing |  | invalidProperties |
| expiryDateTimeNotAllowed |  | invalidProperties |
| financialInstrumentIdentificationNotUnique | JSONPath pointer to identification | invalidInstrument |
| financialInstrumentIdentificationTypeNotSupported |  | invalidProperties |
| financialInstrumentNotAllowedViaInterface | JSONPath pointer to instrument | invalidInstrument |
| financialInstrumentNotFound |  | invalidInstrument |
| financialInstrumentNotTradedOnMarket | Possibly fieldCombination & freetext description | invalidListing |
| icebergOrderTooLarge | Removed, since not used |  |
| invalidPrices | JSONPath pointer to particular price | invalidProperties |
| limitPriceMissingForExecutionType |  | invalidProperties |
| limitPriceNotAllowedForExecutionType |  | invalidProperties |
| marketCurrentlyBlockedForTrading | Needed as enum? | other |
| marketQuoteNotAvailableForProduct | Needed as enum? | other |
| maximumNumberOfAllocationsExceeded |  | invalidAllocation |
| numberOfAllocationsDeviateFromAllocationsProvided | Removed |  |
| numberOfAllocationsEmpty |  | invalidAllocation |
| numberOfAllocationsZero |  | invalidAllocation |
| orderQuantityDeviatesFromSumOfAllocationQuantities |  | other |
| orderQuantityTooHigh | JSONPath pointer to quantityValue | invalidProperties |
| orderQuantityTooSmall | JSONPath pointer to quantityValue | invalidProperties |
| orderQuantityTypeNotImplemented | JSONPath pointer to quantityType | invalidProperties |
| orderQuantityTypeWrong | JSONPath pointer to quantityType | invalidProperties |
| orderTypeNotSupportedByMarket | Possible extend market in freetext? | invalidProperties |
| placeOfTradeNotImplemented |  | invalidProperties |
| placeOfTradeNotSupported |  | invalidProperties |
| productExpired |  | invalidInstrument |
| selectedTimeInForceNotImplemented |  | invalidProperties |
| stopPriceMissingForExecutionType |  | invalidProperties |
| stopPriceNotAllowedForExecutionType |  | invalidProperties |
| timeInForceAndExpiryDateInconsistent |  | invalidProperties |
| valueTooHigh |  | other |
| wrongDenomination |  | invalidProperties |
| other |  | other |

Mappings of **AllocationCancellationCode**:
| AllocationCancellationCode | Remark | New Cancellation Type |
| -- | -- | -- |
| accountIdentificationMissing | Removed, handled by schema validation |  |
| accountInvalidForOrderPlacement |  | invalidAccount |
| accountTypeMissing | Removed, handled by schema validation |  |
| accountTypeNotMatchingAccount |  | invalidAccount |
| allocationQuantityTooHigh |  | invalidAllocation |
| cashAccountMissing | Removed, handled by schema validation |  |
| cashAccountNotFound |  | invalidAccount |
| insufficientBuyingPower |  | other |
| insufficientQuantityAvailable |  | invalidAllocation |
| invalidCurrencyForAccount |  | invalidListing |
| pretradeCheckFailed | Moved to orderCanellationReason | other |
| safekeepingAccountMissing | Removed, handled by schema validation |  |
| safekeepingAccountNotFound |  | invalidAccount |
| tooManyCashAccountsIndicated | Removed, no more used due to explicit notation |  |
| tooManySafekeepingAccounts | Removed, no more used due to explicit notation |  |
| valueTooHigh |  | invalidProperty & valueTooHigh |
| zeroQuantity |  | invalidProperty & invalidValue |
| other |  | other |