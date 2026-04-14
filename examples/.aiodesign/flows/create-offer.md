# Create Offer Flow

Linear flow for publishing a new exchange offer.

### select-give.md

Select the currency you're giving.
User picks from a list of currencies.

### select-receive.md

Select currencies you want to receive.
Uses `[ multi-select.md ]` for multiple selection.

### set-ratio.md

Enter the exchange rate as a number.
→ invalid input: show error, stay on this screen
→ valid: advance to next step

### set-minimum.md

Enter minimum transaction amount.
→ invalid input: show error, stay on this screen
→ valid: advance to confirmation

### offer-confirm.md

Review all entered details:
- Give currency
- Receive currencies
- Rate
- Minimum amount

→ [ Confirm ]: publish offer, go to offer-detail.md
→ [ Edit ]: return to select-give.md
→ [ Cancel ]: return to market-list.md

## References

- Dialog: `app/dialogs/market/create.py`
- StatesGroup: `CreateOffer`
- States: `set_give → set_receive → set_ratio → set_min → confirm`
