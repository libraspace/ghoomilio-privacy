# Privacy Policy for Ghoomilio

**Last Updated:** November 30, 2026

Welcome to **Ghoomilio** ("we," "our," or "us"). We are committed to protecting your personal information and your right to privacy. This Privacy Policy describes how we collect, store, use, and protect your information when you use our mobile application and related services.

---

## 1. Information We Collect

### A. Information You Provide Directly
* **Account Information:** When you sign in using Google Sign-In, we collect your name, email address, profile photo URL, and unique Google user identifier (`UID`). We do not collect or store your Google account password.
* **Trip & Travel Data:** Trip destinations, start and end dates, currency selections, member lists, sub-trips, itinerary plans, and checklist items you create within the app.
* **Financial & Expense Records:** Expense titles, categories, amounts, paid-by attributes, split ratios, settlements, and receipt image attachments you voluntarily upload.
* **Personal Notes & Communication:** Any travel notes, packing tips, or entries logged inside trip details.

### B. Device and Technical Information
* **Network & Connectivity Status:** We detect network connectivity (`ACCESS_NETWORK_STATE`, `INTERNET`) to sync your offline changes seamlessly with our cloud servers when connectivity is available.
* **Application Diagnostics:** Crash logs and performance diagnostics to fix bugs and improve stability.

---

## 2. How We Use Your Information

We use the data collected strictly for the following purposes:
* **Account Authentication & Session Management:** To securely verify your identity using Google Identity / Firebase Authentication.
* **Trip Synchronization & Real-Time Collaboration:** To synchronize your trips, budgets, expenses, and itinerary items across your devices and with designated trip members you invite.
* **Expense & Ledger Calculations:** To compute split balances, debt settlements, and budget progress.
* **Service Improvement & Security:** To protect against fraudulent access, abuse, and unauthorized modifications to shared trip data.

We **do NOT** sell, rent, or trade your personal information or financial data to third-party advertisers or data brokers.

---

## 3. Data Storage, Security & Retention

* **Storage Provider:** Your data is securely hosted on **Google Cloud / Firebase Firestore** infrastructure with automated SSL/TLS encryption in transit and AES-256 encryption at rest.
* **Zero-Trust Access Control:** Multi-user trip data is guarded by role-based Firestore Security Rules ensuring only authorized trip members can read or write trip expenses.
* **Retention Policy:** Your data is retained for as long as your account is active or as necessary to provide you with the application's services.

---

## 4. Account Deletion & Data Rights (Google Play Compliance)

You have full control over your personal data at all times.

### In-App Account Deletion
You can permanently delete your account and all associated data directly inside the Ghoomilio app:
1. Open **Ghoomilio**.
2. Tap your **Profile icon** (top-right corner of the Home screen).
3. Scroll down and tap **Delete Account**.
4. Confirm the warning dialog.
5. All your user profile records (`users/{uid}`), preferences, and personal references are immediately wiped from Firebase Firestore, and your Firebase Authentication credential is permanently deleted.

### Web-Based Account & Data Deletion Request
If you have uninstalled the app or cannot access your device, you can request full account and data deletion by emailing:
* **Support Email:** `libraspace@gmail.com`
* **Subject:** `Ghoomilio Account Deletion Request`
* **Requirement:** Please send the request from the Google account email address associated with your Ghoomilio account. We will process and confirm permanent data deletion within 7 business days.

---

## 5. Third-Party Services

Our app integrates with trusted third-party services:
* **Google Identity / Credential Manager:** For secure OAuth2 authentication.
* **Google Cloud Platform / Firebase:** For cloud database storage, authentication, and hosting.

Each third-party service operates under its respective privacy policy and strict security standards.

---

## 6. Children's Privacy
Ghoomilio is not intended for use by children under the age of 13. We do not knowingly collect personal identifiable information from children under 13.

---

## 7. Changes to This Privacy Policy
We may update our Privacy Policy periodically. We will notify you of any changes by updating the "Last Updated" date at the top of this document.

---

## 8. Contact Us
If you have any questions, feedback, or data privacy requests regarding this Privacy Policy:
* **Developer/Entity:** Ghoomilio Travel & Expense Team
* **Support Contact:** `libraspace@gmail.com`
