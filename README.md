# CIMB Digital Bank - Decorator Design Pattern

## Problem Statement
CIMB is a digital bank that offers GSave and UpSave savings accounts. As with a typical Savings Account, it contains `accountNumber`, `accountName`, and a `balance` for that account.

* The typical savings account offers an interest rate of **1%**. The benefits of the typical savings account is the same with the **"Standard Savings Account"** as compared to other banks.
* The **GSave** account offers an interest rate of **2.5%**. Benefits include the **"Standard Savings Account"** plus access to **"GCash transfer"**.
* The **UpSave** account offers the highest interest rate of **4.0%**. Benefits include the **"Standard Savings Account"** plus **"with Insurance"**.

## UML Class Diagram

```mermaid
classDiagram
    class BankAccount {
        <<interface>>
        +showAccountType() String
        +getInterestRate() Double
        +getBalance() Double
        +showBenefits() String
        +computeBalanceWithInterest() Double
        +showInfo() String
    }

    class BankAccountDecorator {
        <<interface>>
        +setBankAccount(BankAccount) void
    }

    class SavingsAccount {
        -accountNumber: int
        -accountName: String
        -balance: Double
        +showAccountType() String
        +getInterestRate() Double
        +getBalance() Double
        +showBenefits() String
        +computeBalanceWithInterest() Double
        +showInfo() String
    }

    class GSave {
        -bankAccount: BankAccount
        +GSave(BankAccount)
        +setBankAccount(BankAccount) void
        +showAccountType() String
        +getInterestRate() Double
        +getBalance() Double
        +showBenefits() String
        +computeBalanceWithInterest() Double
        +showInfo() String
    }

    class UpSave {
        -bankAccount: BankAccount
        +UpSave(BankAccount)
        +setBankAccount(BankAccount) void
        +showAccountType() String
        +getInterestRate() Double
        +getBalance() Double
        +showBenefits() String
        +computeBalanceWithInterest() Double
        +showInfo() String
    }

    class Cimb {
        +main(String[] args) void
    }

    BankAccount <|.. BankAccountDecorator
    BankAccount <|.. SavingsAccount
    BankAccountDecorator <|.. GSave
    BankAccountDecorator <|.. UpSave
    Cimb --> BankAccount
```
