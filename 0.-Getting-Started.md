# Welcome to the cash-register wiki!

This repository simulates a cashier machine operated by an API.The main entity of this project is the **Machine**. You can operate the machine through different endpoints like payment, withdraw, and others. 

The following is the ERD of this solution.

<img src="https://blog.pleets.org/img/articles/cash-register-erd.png" width="687">

This ERD allows to create multiple cashier machines each with its own transactions. The **balance** table stores the current balance for a cashier machine and contains all details about the bills or coins currently available.

# Enum types

There are some types created for this specific project as enum database types.

## Transaction Types

- base: The initial balance for a cashier machine.
- income: All payments received for a cashier machine.
- outcome: All outcomes gave by a cashier machine as change.
- withdraw: A withdrawl that let the cashier machine in zero values. 

## Machine State

- open: When a cashier machine is able to receive payments or even a withdraw.
- close: When a cashier machines is not able to receive payments or withdraws.

## Exchange Type

- bill: Represents bills
- coin: Represents coins