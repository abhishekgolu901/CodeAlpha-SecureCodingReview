# CodeAlpha Secure Coding Review

A secure Flask login application demonstrating password hashing, SQLite database usage, SQL injection prevention, and secure debugging configuration.

## Features

- Secure password hashing using Werkzeug
- Password verification using `check_password_hash`
- SQLite database for user data
- Parameterized database queries
- SQL injection prevention
- Invalid login handling
- Flask debug mode disabled
- Security review documentation

## Security Improvements

### 1. Password Security
Passwords are stored as secure password hashes instead of plaintext passwords.

### 2. SQL Injection Prevention
Parameterized queries are used to prevent SQL injection attacks.

### 3. Debug Mode
Flask debug mode is disabled to reduce the risk of exposing sensitive debugging information.

## Project Structure

```text
CodeAlpha_SecureCodingReview/
├── login_app.py
├── SECURITY_REVIEW.md
├── .gitignore
└── README.md

Running the Application

Create and activate the virtual environment:
python3 -m venv venv
source venv/bin/activate

Install dependencies:

pip install flask werkzeug
Run the application:

python3 login_app.py

Then open:

http://127.0.0.1:5000/login
Testing

The application was tested with:

Valid login
Invalid password
Invalid username
Password hash verification
SQL injection prevention
Security Review

See SECURITY_REVIEW.md for the detailed security review and testing results.

Disclaimer

This project is created for educational and secure-coding practice purposes.
