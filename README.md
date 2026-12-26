# C# Banking System (Console ATM)

A simple C# console application that simulates an ATM. Users authenticate with a debit card number and PIN, then can check their balance, deposit funds, or withdraw funds.

## Features

- Card number + PIN authentication
- Check account balance
- Deposit funds
- Withdraw funds (with insufficient-balance check)
- Exit the application

## How it works

- Four sample accounts are seeded in memory when the app starts.
- All data is stored in memory only (`List<CardHolder>`); there is no persistence, so balances reset when the app restarts.
- There is **no account creation** and **no transaction history** in this version.

## How to run

```bash
dotnet run
```

Requires the .NET 9 SDK. Runs the `ConsoleApp3` project (`ConsoleApp3.csproj`).

## Built with

- C# (.NET 9)
- Console application
- Object-oriented programming (OOP)
