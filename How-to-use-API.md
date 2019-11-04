### Transfer app supported methods:


Method for adding client (**/client/add**)

```json
{
  "first_name": "Maksim",
  "last_name": "T",
  "middle_name": "V",
  "resident_country": "UK",
  "birthday": "1992-08-14"
}
```

***

Method for adding client account (**/client/account/add**)

```json
{
  "client_param": {
    "client_id": 1
  },
  "currency": "RUB",
  "account_name": "First",
  "country_of_issue": "RU",
  "account_no": 1015454
}
```
**Rules:**

The client account number must start **with 101** for defining our client for creating transactions and controlling balances.

This rule needed for separate transfer transactions between "beneficiary as a client" and "pure beneficiary" from other banks/services/etc..

***

Method for adding beneficiary (**/beneficiary/add**)

```json
{
  "name": "1st beneficiary",
  "street_line": "st1",
  "city": "Moscow",
  "country": "RU",
  "postcode": "1111000"
}
```

***

Method for adding account beneficiary (**/beneficiary/account/add**)

```json
{
  "beneficiary_param": {
    "beneficiary_id": 1
  },
  "currency": "RUB",
  "account_name": "First",
  "account_no": 1021145
}
```

**Rules:**

If beneficiary our client, 
he must be added through Beneficiary method, and their account number must be the same as their client account number


***


Method for refill client account (**/transaction/refill**)

```json
{
  "account_no": 1015454,
  "amount": 10000.00,
  "currency": "RUB"
}
```

***

Method for transfer money between client and beneficiary accounts (**/transaction/transfer**)

```json
{
  "account_no_sender": 1015454,
  "account_no_receiver": 1021145,
  "change_currency": "RUB",
  "amount": 150.4
}
```

***

Method for getting transaction info (**/client/account/transaction/details/:account_no**)


Account_no is a client account number

***

All methods is POST, except transaction info - GET
