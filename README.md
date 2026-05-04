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

1. Begin by accessing the application and logging in with a valid user account to establish an authenticated session.

2. Explore the application interface to understand how different features interact with backend services.

3. Open the browser’s developer tools and navigate to the Network tab to monitor all API requests and responses.

4. While interacting with the application, observe the API calls being made, especially those related to user data.

5. Identify any endpoints that return user-specific information and examine their responses carefully.

6. Evaluate whether the data returned by these endpoints is appropriate or if it includes unnecessary sensitive information.

7. Look for indicators of exposed confidential data, such as hashed passwords or internal identifiers.

8. Analyze the implications of such exposure and determine whether proper data protection measures are in place.

9. Based on the findings, classify the issue under Sensitive Data Exposure if sensitive information is unnecessarily disclosed.

10. Document the observations and summarize the security impact within a controlled and ethical testing environment.
## ⚠️ Disclaimer
This project is for **educational purposes only**.  
All testing was performed in a controlled lab environment.

## 🛠️ Skills Learned
- API security testing
- Identifying sensitive data exposure
- Ethical hacking fundamentals

## 📚 Reference
https://owasp.org/www-project-juice-shop/

