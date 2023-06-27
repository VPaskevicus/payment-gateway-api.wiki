
## Purpose
The Payment Gateway API allows a merchant to offer a way for their shoppers to pay for their product. The API also allows retrieving details of previously made payments.

## Assumptions
- Merchant is able to submit a single payment request for a transaction between merchant and shopper.
- Payment requests can be created via any merchant account as long as the merchant id is present.
- The request will contain only the shopper's card details and will rely on that given the merchant id acquiring bank will fetch the merchant's active cart to process the payment transaction.
- Users have to register before retrieving the authentication token in order to create a payment and get the payment details.
- Any user can access any payment details as long as they have the payment id.

## Deliverables checklist
### Main requirements
- [x] Request validation
- [x] Store card information in the data store
- [x] Forward the payment to acquiring bank
- [x] Receive the response from acquiring bank
- [x] A merchant able to process a payment through the payment gateway
- [x] A merchant able to receive either a successful or unsuccessful response
- [x] A merchant able to retrieve the details of a previously made payment
- [x] The response should include a masked card number and card details along with a status code that indicates the result of the payment
- [x] Payment request includes fields such as the card number, expiry month/date, amount, currency, and CVV
- [x] Acquiring bank component should be able to be switched out for a real bank once we move into production
- [x] A bank response returns a unique identifier and a status that indicates whether the payment was successful

### Bonus 
- [x] Application logging
- [ ] Application metrics
- [x] Containerization
- [x] Authentication
- [x] API client
- [x] Build script / CI
- [ ] Performance testing
- [ ] Encryption
- [ ] Data storage