### Transfer app supported methods:


Method for adding our client (**/client/add**)

```json
{
  "first_name": "Maksim",
  "last_name": "T",
  "middle_name": "V",
  "resident_country": "UK",
  "birthday": "1992-08-14"
}
```
**Rules:**

Client account number must be start with **101**, for define transfer transaction and controlling balances 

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
Method for adding beneficiary (**/beneficiary/add**)

**Rules:**

If Beneficiary our client, 
he must be add through api, and account number must be same than client account


```json
{
  "name": "1st beneficiary",
  "street_line": "st1",
  "city": "Moscow",
  "country": "RU",
  "postcode": "1111000"
}
```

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

Method for refill client account (**/transaction/refill**)

```json
{
  "account_no": 1015454,
  "amount": 10000.00,
  "currency": "RUB"
}
```

Method for transfer money between client and beneficiary accounts (**/transaction/transfer**)

```json
{
  "account_no_sender": 1015454,
  "account_no_receiver": 1021145,
  "change_currency": "RUB",
  "amount": 150.4
}
```

Method for getting info (**/client/account/transaction/details/:account_no**)

where account_no is client account number


