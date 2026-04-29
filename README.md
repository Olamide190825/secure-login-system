# secure-login-system
# Secure Login System (SQL Injection Prevention)

## 📌 Project Overview
This project was developed after identifying a SQL Injection vulnerability in a web application. The goal was to redesign the login system to eliminate the vulnerability and improve security.

## 🚨 The Problem
The original login system was vulnerable to SQL Injection because user input was directly inserted into SQL queries. This allowed attackers to bypass authentication.

## 🔐 The Solution
The system was secured by:
- Using prepared statements
- Validating user input
- Avoiding direct query concatenation

## 🛠 Tools & Technologies
- PHP
- MySQL
- DVWA (for testing)

## 🧪 Testing
The system was tested against SQL Injection attacks and was no longer vulnerable.

## ✅ Result
Successfully built a secure login system that prevents SQL Injection attacks.

## 📚 What I Learned
- How SQL Injection works
- How to secure authentication systems
- Importance of input validation and prepared statements

