To query the current balance of a cashier machine you can consume the **balance** endpoint.

**GET** /api/v1/balance/POS-01

An example response of this request could be

```json
{
    "status": {
        "code": 1000
    },
    "cash": [
        {
            "exchange_type": "bill",
            "amount": 20000,
            "quantity": 5
        },
        {
            "exchange_type": "bill",
            "amount": 10000,
            "quantity": 2
        },
        {
            "exchange_type": "bill",
            "amount": 5000,
            "quantity": 2
        }
    ]
}
```