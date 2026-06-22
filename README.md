# 🛡️ AI Password Generator

A modern, clean, and highly secure client-side Password Generator. It features custom password rules (length, inclusion of uppercase/lowercase/numbers/special characters, and exclusion of similar characters), a real-time password strength and entropy estimator, persistent local history, a user registration/login flow (stored in local storage), and a premium glassmorphic dark/light theme.

---

## 🚀 How to Run

Since this is a fully client-side static web application, you can run it either by opening the `index.html` file directly in your browser or by spinning up a local development web server.

### Method 1: Open Directly in Browser (Quick Start)

#### 🍎 macOS
Double-click `index.html` in Finder, or run the following command in your terminal:
```bash
open index.html
```

#### 🪟 Windows
Double-click `index.html` in File Explorer, or run one of the following commands in your command prompt or PowerShell:

**Command Prompt (cmd):**
```cmd
start index.html
```

**PowerShell:**
```powershell
Start-Process index.html
```

---

### Method 2: Run a Local Development Server (Recommended)

Running a local web server is the recommended approach for local development, as it avoids potential browser security/CORS restrictions and ensures smooth operation of all resources.

#### Option A: Using Python (No installation needed if Python is installed)

##### 🍎 macOS
Open your terminal and run:
```bash
python3 -m http.server 8000
```
Then open [http://localhost:8000](http://localhost:8000) in your browser.

##### 🪟 Windows
Open Command Prompt or PowerShell and run:
```cmd
python -m http.server 8000
```
Then open [http://localhost:8000](http://localhost:8000) in your browser.

#### Option B: Using Node.js (Requires Node.js installed)

##### 🍎 macOS & 🪟 Windows
You can run a lightweight server without installing any packages globally using `npx`:
```bash
npx serve
```
Or:
```bash
npx http-server
```
Then open the localhost link provided in the command output (typically [http://localhost:3000](http://localhost:3000) or [http://localhost:8080](http://localhost:8080)).

---

## 🛠️ Features
- **Deterministic & Cryptographic Randomness:** Uses the standard `crypto.getRandomValues` Web API for generating cryptographically secure passwords.
- **Customizable Criteria:** Set custom lengths, character set inclusions, similar-character exclusions, or select a memorable words mode.
- **Strength Estimator:** Real-time calculation of password complexity, entropy score, and custom feedback.
- **Password History:** Secure client-side saving of generated password history (stored locally).
- **Glassmorphic UI:** Smooth, high-contrast visual design supporting seamless toggle between dark and light modes.
