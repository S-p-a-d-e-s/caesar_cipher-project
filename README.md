
# Caesar-Cipher project

A modern **client-side encryption & decryption web application** built using HTML, CSS, and JavaScript.
This project allows users to securely encrypt and decrypt data using AES encryption with an intuitive dashboard and analytics.

# Authentication
* Simple login system using `sessionStorage`
* Protected routes (Dashboard, Encrypt, Decrypt pages)

# Encryption & Decryption
* AES Encryption using **CryptoJS**
* Secure key-based encryption/decryption
* Copy & download encrypted/decrypted data

# Dashboard
* User profile display (username, email, login time)
* Usage statistics:
  * Total encryptions
  * Total decryptions
* Recent activity tracking
* Quick navigation buttons

# Profile Management
* Edit username and email
* OTP verification for email update
* Modal-based UI for smooth interaction

# Tech Stack
* Frontend: HTML, CSS, JavaScript
* Libraries:
  * CryptoJS (Encryption)
  * Chart.js (Graphs)
* Storage:
  * sessionStorage (auth & user data)
  * localStorage (stats & activity)

# Project Structure
```
📁 project-folder
│
├── index.html        # Login page
├── dashboard.html    # Main dashboard
├── encrypt.html      # Encryption page
├── decrypt.html      # Decryption page
├── README.md         # Project documentation
```

# How to Run
1. Download or clone the repository:
   git clone https://github.com/your-username/secure-encryption-app.git

2. Open the project folder

3. Run:
   * Open `index.html` in your browser

# Workflow
1. Login → Dashboard
2. Choose:
   * Encrypt Data
   * Decrypt Data
3. View stats & activity updates in dashboard
4. Edit profile with OTP verification

# Security Note
* This is a **client-side application**
* Data is not stored on any server
* Encryption happens locally in the browser
* OTP is simulated (for demo purposes)

# Future Improvements
* Backend integration (Node.js / Firebase)
* Real email OTP system
* File encryption support
* Multi-user authentication
* Cloud storage integration

# Author
Developed by Faiz


