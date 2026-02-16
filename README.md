# 🏦 Bank Management System (C Language)

## 📌 Project Description

This is a simple Bank Management System written in C programming language.
The program allows users to create accounts, deposit money, withdraw money,
and check account balance. All records are stored in a binary file.

---

## ⚙️ Features

- Create a new account
- Deposit money
- Withdraw money
- Check balance
- Data stored using file handling (account.dat)
- Menu-driven console interface

---

## 🛠 Technologies Used

- C Programming Language
- Standard Libraries:
  - stdio.h
  - string.h

---

## 📁 Project Structure

```
Bank-Management-System/
│
├── main.c
├── account.dat   (auto-created after first account)
└── README.md
```

---

## 🧠 How It Works

### 1. Create Account
- User enters name and account number.
- Initial balance is set to 0.
- Data is saved in account.dat file.

### 2. Deposit Money
- Enter account number.
- If found, amount is added to balance.

### 3. Withdraw Money
- Enter account number.
- If sufficient balance exists, money is deducted.

### 4. Check Balance
- Enter account number.
- Displays current balance.

---

## ▶️ How to Compile and Run

### Using GCC

```bash
gcc main.c -o bank
./bank
```

### On Windows (MinGW)

```bash
gcc main.c -o bank.exe
bank.exe
```

---

## 💾 Data Storage

All account data is stored in:

```
account.dat
```

The file is created automatically when the first account is created.

---

## ⚠️ Limitations

- No password security
- No duplicate account check
- No account deletion feature
- Console-based system only

---

## 🚀 Future Improvements

- Add password authentication
- Prevent duplicate account numbers
- Add transaction history
- Add GUI interface

---

## 👨‍💻 Author

Created as a learning project in C programming.
