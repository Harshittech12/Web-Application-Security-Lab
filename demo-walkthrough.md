
# Web Application Security Lab – Practical Demo Walkthrough

## 1. Introduction

This document demonstrates the practical activities performed as part of the Web Application Security Lab.

The lab focuses on understanding web application communication, HTTP requests and responses, cookies, sessions, authentication, and common web security risks.

## 2. Lab Environment

Tools and technologies used:

- OWASP Juice Shop
- Docker
- Google Chrome
- Chrome Developer Tools
- Network Inspection
- HTTP and Browser Cookies

## 3. Setting Up the Lab

OWASP Juice Shop was used as a local testing environment.

Start the application using Docker:

```bash
docker run --rm -p 3000:3000 bkimminich/juice-shop
```

Open the application in the browser:

http://localhost:3000

## 4. Application Overview

The Juice Shop homepage was explored to understand its interface, available features, and basic application functionality.

## 5. HTTP Network Inspection

Steps performed:

1. Open Chrome Developer Tools.
2. Navigate to the Network tab.
3. Reload the application.
4. Inspect HTTP requests and responses.
5. Observe request methods, status codes, headers, and response data.

This helped understand how browsers communicate with web applications.

## 6. Cookies and Session Analysis

Browser storage and cookies were inspected using Developer Tools.

The following security attributes were studied:

- HttpOnly
- Secure
- SameSite
- Cookie expiration

These attributes help improve session security and reduce certain web-based attacks.

## 7. Authentication Testing

The application's login and logout functionality was explored.

The following activities were examined:

- Login request and response.
- Authentication-related network activity.
- Session behavior after login.
- Logout functionality.
- Changes in browser storage and session state.

## 8. Security Observations

The practical exercise helped understand:

- HTTP communication and data exchange.
- Authentication and session management.
- Cookie security attributes.
- Common OWASP Top 10 security risks.
- The importance of secure application configuration.

## 9. Security Recommendations

Recommended security practices include:

- Enforce HTTPS.
- Apply secure cookie attributes.
- Implement proper authentication controls.
- Validate and sanitize user inputs.
- Use secure session management.
- Follow OWASP security guidelines.

## 10. Conclusion

This practical demonstration provided hands-on exposure to web application security concepts and browser-based security analysis.

It improved understanding of HTTP communication, cookies, authentication, session management, and security best practices.

The lab was conducted in a local testing environment for educational purposes.
