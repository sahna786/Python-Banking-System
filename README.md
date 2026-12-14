# Banking System Application

A simple banking application that allows users to securely log in to their accounts, deposit funds, and withdraw money while maintaining accurate balance updates and input validation.

## 📋 Features

1. Account Login

User Authentication: Allows users to log in using their account number/username and PIN/password.

Credential Validation: Verifies entered credentials against stored user records.

Error Handling: Displays clear and appropriate error messages for invalid login attempts.

2. Amount Deposit

Fund Addition: Enables logged-in users to deposit money into their account.

Input Validation: Ensures that the deposit amount is strictly greater than zero.

Balance Update: Automatically updates and displays the current account balance immediately after a successful deposit.

3. Amount Withdrawal

Fund Deduction: Allows logged-in users to withdraw money from their account.

Input Validation: Ensures the withdrawal amount is strictly greater than zero.

Overdraft Protection: Prevents withdrawals that exceed the currently available account balance.

Balance Update: Displays the remaining balance immediately after a successful withdrawal.

## 🛡️ Validation Rules Summary

Login: Must match an existing account and corresponding PIN/password.

Deposit: amount > 0

Withdrawal: 0 < amount <= current_balance
