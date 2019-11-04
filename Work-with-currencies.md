API supports transaction with difference currency

Consider several scenario:

| Cleint        | Transfer      | Beneficiary  |
| ------------- |-------------  | ----- |
| RUB           | RUB           |  EUR  |
| RUB           | USD           |  EUR  |
| USD           | RUB           |  RUB  |


Of course, service support transaction, 
when all participans having same currency.



All transaction appears on TRANSACTION table and balances changed on BALANCE table. 


If client and beneficary our clients, creating two transactions.