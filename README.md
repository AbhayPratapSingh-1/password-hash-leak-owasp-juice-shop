# password-hash-leak-owasp-juice-shop
Sensitive Data Exposure Vulnerability - OWASP Juice shop - Password Hash Leak Challenge


# 🔐 OWASP Juice Shop – Password Hash Leak Challenge

This project demonstrates the **Sensitive Data Exposure** vulnerability by solving the **Password Hash Leak** challenge in OWASP Juice Shop.

## 📌 Objective
Obtain the password hash of the currently logged-in user through a vulnerable REST API endpoint.

## 🧪 Lab Environment
- Application: OWASP Juice Shop
- Type: Intentionally vulnerable web app
- Category: Sensitive Data Exposure

## 🎥 Video Demonstration
Watch here: https://youtu.be/oxz6hje9OdE?si=IbF2YWRxVbwvbDTX

## ⚙️ Steps Performed
This walkthrough demonstrates how a Sensitive Data Exposure vulnerability can occur in a web application through insecure API design.

1. The application is accessed and a valid user session is established by logging in.

2. The client-side behavior of the application is analyzed to understand how it communicates with the backend services.

3. Network traffic is inspected using browser developer tools to observe API requests and responses exchanged with the server.

4. During this analysis, an API endpoint is identified that returns user-related data.

5. The endpoint is evaluated for proper access control and data handling practices.

6. It is observed that the response from the endpoint includes sensitive information that should not be exposed to the client.

7. Among the exposed data, a password hash associated with the authenticated user is found.

8. This indicates a failure in protecting sensitive data at the API level.

9. The issue is categorized under Sensitive Data Exposure, as confidential information is unnecessarily disclosed.

10. The findings are documented and demonstrated within a controlled lab environment.

## ⚠️ Disclaimer
This project is for **educational purposes only**.  
All testing was performed in a controlled lab environment.

## 🛠️ Skills Learned
- API security testing
- Identifying sensitive data exposure
- Ethical hacking fundamentals

## 📚 Reference
https://owasp.org/www-project-juice-shop/

