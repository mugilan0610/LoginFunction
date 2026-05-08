# NexAuth | Ultimate Secure Intelligence Portal

NexAuth is a premium, high-performance authentication system designed with a modern glassmorphism aesthetic. It features a robust PHP backend, persistent SQLite3 storage, and advanced security protocols including BCRYPT hashing and CSRF protection.

![NexAuth UI](https://img.shields.io/badge/UI-Glassmorphism-blueviolet)
![PHP](https://img.shields.io/badge/PHP-8.4-777bb4)
![Database](https://img.shields.io/badge/Database-SQLite3-003b57)

## 🚀 Key Features

- **Advanced Authentication**: Secure Login & Signup with robust email validation.
- **Social Integration**: Integrated with Real Google Identity Services.
- **Biometric Ready**: Built-in support for Device Biometrics (Fingerprint/FaceID) via WebAuthn.
- **Live Dashboard**: Real-time System Clock and Session Uptime tracking.
- **Intelligence Logs**: Detailed activity logs tracking every entry, token generation, and timestamp in IST.
- **Premium Aesthetics**: Fully responsive UI featuring animated mesh backgrounds and interactive cards.

## 🛠️ Technology Stack

- **Backend**: PHP 8.4+
- **Database**: SQLite3 (Persistent)
- **Frontend**: Vanilla HTML5, CSS3 (Custom Design System), Font Awesome 6.4
- **Security**: BCRYPT Hashing, CSRF Tokens, Secure Session Management

## ⚙️ Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/mugilan0610/LoginFunction.git
   cd LoginFunction
   ```

2. **Start the Development Server**:
   Ensure you have PHP installed and run the following command to enable all required extensions:
   ```bash
   php -d extension_dir="C:\php-8.4.21\ext" -d extension=sqlite3 -d extension=openssl -d extension=mbstring -S localhost:8000 Index.php
   ```

3. **Access the Portal**:
   Open your browser and navigate to `http://localhost:8000`.

## 🔒 Security Configuration

To enable **Google Sign-In**, you must update the `data-client_id` in `Index.php` with your own ID from the [Google Cloud Console](https://console.cloud.google.com/) and register `http://localhost:8000` as an authorized origin.

---
## Login - Page

<img width="1366" height="645" alt="login page" src="https://github.com/user-attachments/assets/a6d191be-3577-4b45-bc52-103244297963" />

---
## Create Identity
<img width="1366" height="645" alt="create identity" src="https://github.com/user-attachments/assets/cbee1690-c0e4-43d4-9461-a41d89eb8851" />

----
## Acess Portal
<img width="1366" height="1067" alt="acess portal" src="https://github.com/user-attachments/assets/fcd8f272-2c60-4e34-a147-474ef5dec300" />

-----
Designed with ❤️ Mugilan M for Secure Intelligence.
