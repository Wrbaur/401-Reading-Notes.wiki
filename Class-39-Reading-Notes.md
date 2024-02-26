# SQLi with Burp Suite, WebGoat


## Reading & Resources
- [Understanding SQL Injection, Identification and Prevention](https://www.varonis.com/blog/sql-injection-identification-and-prevention-part-1/)

- ChatGPT, Google, Bard

## Why this is important. 
- SQL is a common attack vector that allows hackers to manipulate databases through malicious SQL queries, and potentially gain unauthorized access to sensitive info.

## What is SQL injection?
- This is a type of cyber attack where the attacker injects malicious code into fields of a web app, exploiting vulnerabilities in the applications database layer to execute unauthorized commands

## Can you give an example of how a hacker could use SQL injection to gain unauthorized access?
- It could be used to bypass authentication by creating SQL queries into login fields. 

## What are some ways to prevent SQL injection attacks on a web server?
- Devs should use parameterized queries or prepared statements, validate and sanitize user input, limit database permissions, and keep software and patches up to date