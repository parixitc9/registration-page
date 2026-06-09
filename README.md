Here is a complete, well-structured `README.md` file tailored for your GitHub repository. It covers the setup, features, and deployment steps so anyone looking at your repo will know exactly how the system works.

---

# HackNova Registration System

A lightweight, serverless registration portal built for hackathons, tech-talks, and technical events. This system provides a dynamic frontend for participants and utilizes Google Apps Script as a backend to log hierarchical team data into Google Sheets while automatically dispatching email confirmations.

Built with scalability and minimal overhead in mind, it is an ideal solution for IEEE student branch events or campus-wide technical competitions at institutions like RNGPIT.

## 🚀 Features

* **Dynamic Form Fields:** Automatically adjusts the number of input fields based on the selected team size (2-4 members).
* **Serverless Architecture:** Completely bypasses the need for a traditional backend server or database hosting by leveraging Google Apps Script.
* **Hierarchical Data Logging:** Organizes Google Sheet data intelligently, highlighting Team Leaders in bold with a distinct background color, followed by nested rows for respective team members.
* **Automated Email Notifications:** Instantly sends out a customizable confirmation email to the team leader upon successful registration.
* **Responsive UI:** A modern, cyber-themed interface built with pure CSS and Space Grotesk/Bebas Neue fonts.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Backend:** Google Apps Script (JavaScript)
* **Database:** Google Sheets
* **API Communication:** Fetch API (`POST` requests with `FormData`)

---

## 📂 Repository Structure

```text
├── index.html       # Landing page (optional/assumed)
├── register.html    # The main registration form and dynamic UI logic
└── backend.gs       # The Google Apps Script code (to be pasted into Google script editor)

```

*(Note: The `backend.gs` file is provided in this repository for version control, but the code must be hosted on Google Apps Script to function).*

---

## ⚙️ Setup & Deployment Guide

### 1. Database Setup (Google Sheets)

1. Create a new Google Sheet named `HackNova Registrations`.
2. Set up exactly these headers in **Row 1**:
* `Timestamp` | `Team Name` | `College` | `Domain` | `Role` | `Name` | `Email` | `Phone`


3. Freeze the top row (`View > Freeze > 1 row`).

### 2. Backend Setup (Google Apps Script)

1. In your Google Sheet, navigate to `Extensions > Apps Script`.
2. Clear the default code and paste the contents of `backend.gs` (the script provided in step 2 of the setup).
3. Click the **Save** icon.
4. Click **Deploy > New deployment**.
5. Select **Web app** as the deployment type.
* **Execute as:** `Me`
* **Who has access:** `Anyone`


6. Click **Deploy** and authorize the necessary permissions (Google Drive and Gmail access).
7. Copy the generated **Web App URL**.

### 3. Frontend Setup

1. Open `register.html` in your code editor.
2. Scroll to the bottom `<script>` section.
3. Locate the `GOOGLE_SCRIPT_URL` variable and replace the placeholder with your deployed Web App URL:
```javascript
const GOOGLE_SCRIPT_URL = 'YOUR_WEB_APP_URL_HERE';

```


4. Host the `register.html` file on any static hosting service (GitHub Pages, Netlify, Vercel, etc.).

---

## 📝 Important Maintenance Notes

> **Updating the Backend:** If you ever make changes to the Google Apps Script code (e.g., modifying the email template), simply saving the file is not enough. You must deploy it as a **New Version** (`Deploy > Manage deployments > Edit > New version`) for the live form to recognize the updates.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! If you want to add features like QR code generation for check-ins or an automated domain-sorting script, feel free to fork this repository and submit a pull request.
