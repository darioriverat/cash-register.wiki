The first step is to create a Cashier Machine. You can do that by executing the following command.

`php artisan make:machine machineName`

For example, you can create a cashier machine named POS-01.

`php artisan make:machine POS-01`

When you have created a cashier machine this is not able to accept payments yet. You must first define the initial balance for that cashier machine. However you can query the current balance at any time.

**POST** /api/v1/balance/POS-01

```json
{
    "status": {
        "code": 1000
    },
    "cash": []
}
```

In later pages I'm gonna show you how to create the initial balance, perform payments, perform a withdraw and all operations you can do.