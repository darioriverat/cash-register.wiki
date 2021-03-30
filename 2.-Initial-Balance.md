You can create the initial balance for a cashier machine consuming the **initial-balance** endpoint.

**POST** /api/v1/initial-balance

```json
{
    "machine": "POS-01",
    "cash": [
        {
            "exchange_type": "bill",
            "amount": "20000",
            "quantity": 4
        },
        {
            "exchange_type": "bill",
            "amount": "5000",
            "quantity": 5
        }
    ]
}
```

In the example above we are putting 4 bills of 20000 and 5 bills of 5000 inside the machine as initial balance.