# Login and Registration System

This project is a simple **C++ Login and Registration System** that allows users to **register** with a username and password, and then **log in** using their credentials. It demonstrates the basic use of **file handling**, **user authentication**, and **input validation** in C++.

## Features
- User **registration** with username and password  
- User **login** authentication  
- Data stored persistently in a file  
- Simple **menu-driven interface**  

## Technologies Used
- **C++** (Core language)  
- **File Handling** for storing user credentials  

## How to Run
1. Clone or download the repository.  
2. Open the project in your C++ IDE or terminal.  
3. Compile the program:
   ```bash
   g++ "Login and Registration System.cpp" -o login_system
   ```
4. Run the executable:
   ```bash
   ./login_system
   ```

## Example Usage
```
Welcome! Please choose an option:
1. Register
2. Login
3. Exit
```

- If you choose **Register**, you’ll be asked to create a username and password.  
- If you choose **Login**, enter your previously registered credentials.  
- If the details match, access is granted.  

## Future Improvements
- Encrypt passwords for better security  
- Add password reset functionality  
- Support multiple users with profile data  
