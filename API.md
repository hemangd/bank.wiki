This document will list all the available methods with their relevant fields. Examples will be given in the CLI and HTTP API documents.

__For the CLI: Request parameters need to maintain their order__

## Account
Code: `acmt`

### Open Account
Code: `1` or `7`

__Request__
- AccountHolderGivenName
- AccountHolderFamilyName
- AccountHolderDateOfBirth
- AccountHolderIdentificationNumber
- AccountHolderContactNumber1
- AccountHolderContactNumber2
- AccountHolderEmailAddress
- AccountHolderAddressLine1
- AccountHolderAddressLine2
- AccountHolderAddressLine3
- AccountHolderPostalCode

__Response__
- AccountNumber, Error

### Fetch Accounts
Code: `1000`

__Request__
- Token

__Response__
- JSON of `[]AccountDetails`

### Fetch Single Accounts
Code: `1001`

__Request__
- Token

__Response__
- JSON of current user's account `AccountDetails`

### Fetch Single Account By IdentificationNumber
Code: `1002`

__Request__
- `accountHolderIdentificationNumber`

__Response__
- JSON of requested user's account `AccountDetails`

## App auth
Code: `appauth`

### Auth existing
_Extends token_
Code: `1`

__Request__
- Token

__Response__
- Message, error

### Log in
Code: `2`

__Request__
- User
- Password

__Response__
- Token, error

### Create auth account
Code: `3`

__Request__
- User
- Password

__Response__
- Token, error

### Remove auth account
Code: `4`

__Request__
- User
- Password (hashed using `sha512`)

__Response__
- Message, error

## Payments
Code: `pain`

### Credit Transfer
Code: `1`

__Request__
- Token
- SenderAccount@SenderBankAccount
- ReceiverAccount@ReceiverBankAccount
- Amount

__Response__
- Message, error

### Deposit
Code: `1000`

__Request__
- Token
- AccountNumber@BankNumber [Must be token user's account]
- Amount

__Response__
- Message, token