API supports transaction with difference currency

Consider several scenarios:

| Client        | Transfer      | Beneficiary  |
| ------------- |-------------  | ----- |
| RUB           | RUB           |  EUR  |
| RUB           | USD           |  EUR  |
| USD           | RUB           |  RUB  |


Of course, the service also supports transactions when all participans have the same currency.

All transactions appear on TRANSACTION table and balances changed on BALANCE table.

If both the sender and the receiver are our clients, 
the platform creates two transactions.