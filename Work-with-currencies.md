### Consider several scenarios:

| Client        | Transfer      | Beneficiary  |
| ------------- |-------------  | ----- |
| RUB           | RUB           |  EUR  |
| RUB           | USD           |  EUR  |
| USD           | RUB           |  RUB  |

API supports transaction with difference currency


***

### 1 Scenario

* Check and Withdraw funds, otherwise response INSUFFICIENT_FUNDS (RUB - RUB)
* Change currency (RUB->EUR)
* Refill client balance, if beneficiary is a our client (EUR + EUR)
* Response with TRANSFER_COMPLETED, otherwise ERROR_OCCURED

### 2 Scenario

* Change currency (RUB->USD)
* Check and Withdraw funds, otherwise response INSUFFICIENT_FUNDS (USD->USD)
* Change currency (USD->EUR)
* Refill client balance, if beneficiary is a our client (EUR + EUR)
* Response TRANSFER_COMPLETED, otherwise ERROR_OCCURED

### 2 Scenario

* Change currency (RUB->USD)
* Check and Withdraw funds, otherwise response INSUFFICIENT_FUNDS (USD->USD)
* Change currency (USD->EUR)
* Refill client balance, if beneficiary is a our client (EUR + EUR)
* Response TRANSFER_COMPLETED, otherwise ERROR_OCCURED

### 3 Scenario

* Change currency (USD->RUB)
* Check and Withdraw funds, otherwise response INSUFFICIENT_FUNDS (RUB->RUB)
* Refill client balance, if beneficiary is a our client (RUB + RUB)
* Response TRANSFER_COMPLETED, otherwise ERROR_OCCURED



***

### Note

Of course, the service also supports transactions when all participans have the same currency.

All transactions appear on TRANSACTION table and balances changed on BALANCE table.

If both the sender and the receiver are our clients, 
the platform creates two transactions.