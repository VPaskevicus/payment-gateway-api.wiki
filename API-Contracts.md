# Create Payment
POST https://api.checkout.com/payment
## Request
### Request properties and validation requirement
CreatePaymentRequest
|           Property |        Type |                   Validation Requirement |
|-------------------:|------------:|------------------------------------------|
|           shopperId|         Guid| Required
|          merchantId|         Guid| Required
|            currency|       string| Required, length of 3 characters
|              amount|      decimal| Required
|         cardDetails|       object| Required

CardDetails
|           Property |        Type |                   Validation Requirement |
|-------------------:|------------:|------------------------------------------|
|          nameOnCard|       string| Required, the length between 5 and 70
|          cardNumber|       string| Required, numeric with a length of 16 
|     expirationMonth|          int| Required, range between 1 and 12
|      expirationYear|          int| Required, numeric with a length of 4, starting from the current year 
|        securityCode|          int| Required, range between 100 and 999

### REQUEST BODY (required)
```
{
    "shopperId": "8cb389ba-64dc-4f77-9250-b0ea046d9273",
    "merchantId": "52d59ba9-0fb2-4ca5-82a1-efa3f17fe12c",
    "currency": "gbp",
    "amount": 156.60,
    "cardDetails": {
        "nameOnCard": "Vladimirs Paskevicus",
        "cardNumber": "1243123412341234",
        "expirationMonth": 3,
        "expirationYear": 2027,
        "securityCode": 555
    }
}
```

## Responses
### Payment Transaction Response Codes
|       ResponseCode |    Response Message | Response Type                            |
|-------------------:|--------------------:|------------------------------------------|
|                 001|             Complete| The payment transaction is complete
|                 002|             Approved| The transaction to be processed
|                 003|             Declined| The payment is declined 

### 200 OK
RESPONSE BODY
```
{
    "payment": {
        "id": "6e8e4b2e-fb16-4d22-92dd-ca6d7c903e18",
        "statusCode": "001"
    }
}
```

### 401 Unauthorized
RESPONSE BODY
```
{
    "type": "https://tools.ietf.org/html/rfc7235#section-3.1",
    "title": "Unauthorized",
    "status": 401,
    "traceId": "00-2e5a3bc2fbf53b128cfb8f5abaab9759-de26c2b86399879c-00"
}
```

### 400 Bad Request
RESPONSE BODY
```
{
    "title": "One or more validation errors occurred.",
    "status": 400,
    "errors": [
        "Shopper id is required",
        "Merchant id is required",
    	"Currency is required",
        "Amount is required",
    	"Name on card is required",
  	"Card number is required",
    	"Expiration month is required",
  	"Expiration year is required",
    	"Security code is required"
    ]
}
```
### 500 Internal Server Error
RESPONSE BODY
```
{
    "type": "https://tools.ietf.org/html/rfc7231#section-6.6.1",
    "title": "An error occurred while processing your request.",
    "status": 500,
    "traceId": "00-da2ad4e61bf497a7e14707366f27a184-af0a772788002d0c-00"
}
```

# Get Payment Details
GET https://api.checkout.com/payment/4ac61dd6-4a9f-4f7d-8385-0263ad2d0123
## Responses
### 200 OK
RESPONSE BODY
```
{
    "payment": {
        "id": "b81e58f3-dad1-42ac-b17e-535aa3ae0317",
        "statusCode": "001"
    },
    "shopperId": "8cb389ba-64dc-4f77-9250-b0ea046d9273",
    "merchantId": "52d59ba9-0fb2-4ca5-82a1-efa3f17fe12c",
    "currency": "gbp",
    "amount": 156.60,
    "cardDetails": {
        "nameOnCard": "Vladimirs Paskevicus",
        "cardNumber": "****************",
        "expirationMonth": 3,
        "expirationYear": 2027,
        "securityCode": 555
    }
}
```

### 401 Unauthorized
RESPONSE BODY
```
{
    "type": "https://tools.ietf.org/html/rfc7235#section-3.1",
    "title": "Unauthorized",
    "status": 401,
    "traceId": "00-2e5a3bc2fbf53b128cfb8f5abaab9759-de26c2b86399879c-00"
}
```

### 404 Not Found
RESPONSE BODY
```
{
    "type": "https://tools.ietf.org/html/rfc7231#section-6.5.4",
    "title": "Not Found",
    "status": 404,
    "traceId": "00-7a94f00664a5fd2119611fb655c5549c-6b32cc1a6f86ce25-00"
}
```
### 500 Internal Server Error
RESPONSE BODY
```
{
    "type": "https://tools.ietf.org/html/rfc7231#section-6.6.1",
    "title": "An error occurred while processing your request.",
    "status": 500,
    "traceId": "00-da2ad4e61bf497a7e14707366f27a184-af0a772788002d0c-00"
}
```

# Registration
GET https://api.checkout.com/register
## Request
### Request properties and validation requirement
RegistrationRequest
|           Property |        Type |                   Validation Requirement |
|-------------------:|------------:|------------------------------------------|
|            username|       string| Required
|            password|       string| Required

### REQUEST BODY (required)
```
{
    "userName": "vpaskevicus",
    "passwdord": "123456"
}
```
## Responses
### 201 Created
RESPONSE BODY
```
{
    "username": "vpaskevicus",
    "statusCode": "c_001"
}
```

### 400 Bad Request
RESPONSE BODY
```
{
    "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
    "title": "One or more validation errors occurred.",
    "status": 400,
    "traceId": "00-89015644ce0397ef58c90f934e4769d2-1851e56cdadfe92d-00",
    "errors": {
        "Password": [
            "The Password field is required."
        ]
    }
}
```

### 500 Internal Server Error
RESPONSE BODY
```
{
    "type": "https://tools.ietf.org/html/rfc7231#section-6.6.1",
    "title": "An error occurred while processing your request.",
    "status": 500,
    "traceId": "00-da2ad4e61bf497a7e14707366f27a184-af0a772788002d0c-00"
}
```

# Authentication
GET https://api.checkout.com/authenticate
## Request
### Request properties and validation requirement
RegistrationRequest
|           Property |        Type |                   Validation Requirement |
|-------------------:|------------:|------------------------------------------|
|            username|       string| Required
|            password|       string| Required

### REQUEST BODY (required)
```
{
    "userName": "vpaskevicus",
    "passwdord": "123456"
}
```
## Responses
### 200 OK
RESPONSE BODY
```
{
    "token": "authenticationTokenSfHDshdajs"
}
```

### 401 Unauthorized
RESPONSE BODY
```
{
    "type": "https://tools.ietf.org/html/rfc7235#section-3.1",
    "title": "Unauthorized",
    "status": 401,
    "traceId": "00-2e5a3bc2fbf53b128cfb8f5abaab9759-de26c2b86399879c-00"
}
```

### 400 Bad Request
RESPONSE BODY
```
{
    "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
    "title": "One or more validation errors occurred.",
    "status": 400,
    "traceId": "00-89015644ce0397ef58c90f934e4769d2-1851e56cdadfe92d-00",
    "errors": {
        "Password": [
            "The Password field is required."
        ]
    }
}
```

### 500 Internal Server Error
RESPONSE BODY
```
{
    "type": "https://tools.ietf.org/html/rfc7231#section-6.6.1",
    "title": "An error occurred while processing your request.",
    "status": 500,
    "traceId": "00-da2ad4e61bf497a7e14707366f27a184-af0a772788002d0c-00"
}
```
