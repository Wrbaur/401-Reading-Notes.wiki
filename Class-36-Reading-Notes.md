# XSS with w3af, DVWA

## Reading & Resources 
- [Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)
- ChatGPT, Google, Gemini 


## Why this is important.
- XSS is critical for cybersecurity professionals, it is one of the most common and impactful web security vulnerabilities. XSS allows attackers to compromise user interaction with web applications, potentially leading to theft of sensitive data, unauthorized access and more. 

## Explain how a cross-site scripting attack works in non-technical terms.
- You could be browsing a webpage and you could think that you are clicking a link to another part of the page but that page takes you somewhere and asks for your information to continue. This is an example of a link that could be malicious as it takes you to a fake page to get information from you. 

## What are the three types of XSS attacks?
1. Reflected XSS: This is a script stored on a server and is displayed to users when they visit a page or interact with certain elements 
2. Stored XSS: The malicious scripts are stored on the server and are displayed when they visit a particular page or interact with it. 
3. DOM-based XSS: This is a client-side code, and occurs when the script modifies the Document object model (DOM) unsafely. 

## If an attacker successfully exploits an XSS vulnerability, what malicious actions would they be able to perform?
- Steal information from the user
- Make unauthorized actions on the part of the user 
- Deface the website or add harmful content 
- Gain control over the user's session and access data

## What are some security controls that can be implemented to prevent XSS attacks?
- Input Validation: Validate and sanitize all user inputs to ensure they don't contain malicious code
- Output Validation: Encode user-controllable data before including it in the HTML output to prevent it from being interpreted as active content
- Content Security Policy (CSP): Use CSP to define the source from which certain types of content can be loaded, Reducing the impact of XSS attacks
- Regular Security Audits: Regularly audit the codebase and conduct security testing to identify and fix vulnerabilities that may be found
- Educate Users: Educate users about the risks of XSS and encourage them to use browsers with built-in XSS protection. 

## Bookmark and Review
- [Security Report for In-Production Web Applications](https://www.rapid7.com/globalassets/_pdfs/whitepaperguide/rapid7-tcell-application-security-report.pdf)