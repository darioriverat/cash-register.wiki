To withdraw all money and let the cashier machine in zeros you can consume the **withdraw** endpoint.

**POST** /api/v1/withdraw/POS-01

An example response of this request could be

```json
{
    "status": {
        "code": 1000,
        "description": "successful withdraw"
    }
}
```