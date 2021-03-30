You can perform a payment by consuming the **payment** endpoint.

**POST** /api/v1/payment

```json
{
    "machine": "POS-01",
    "cash": [
        {
            "exchange_type": "bill",
            "amount": "10000",
            "quantity": 2
        },
        {
            "exchange_type": "bill",
            "amount": "20000",
            "quantity": 1
        }
    ],
    "payment": {
        "amount": "25000"
    }
}
```

In the above example we are paying 25000 with 2 bills of 10000 and 1 bill of 20000. Of course, we are waiting to receive a change of 5000. If the cashier machines has enough money we could receive the following response.

```json
{
    "status": {
        "code": 1000,
        "description": "payment approved"
    },
    "change": [
        {
            "exchange_type": "bill",
            "amount": 5000,
            "quantity": 3
        }
    ]
}
```