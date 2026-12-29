# PasswordManager.cpp

Console-based C++ password manager with user registration and login, email format validation, password strength checks, and CRUD operations (`add`, `delete`, `update`, `display`, `search`).

## Notes
- The source code in this repository is currently an educational draft (missing headers, `vector<User>` template, and `xorEncryptDecrypt` implementation).
- Stored `.txt` files currently write credentials without encryption—avoid storing real passwords.

## Build & Run
```bash
g++ -std=c++17 -Wall -Wextra PasswordManager.cpp -o PasswordManager
./PasswordManager
