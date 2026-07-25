# Privacy Policy for PaisaLens

**Effective Date:** July 25, 2026  
**Last Updated:** July 25, 2026  
**Application:** PaisaLens (`com.outliers.paisalens`)  
**Developer:** Outliers Team  
**Contact Email:** privacy@paisalens.app  

---

## Executive Summary

At **PaisaLens**, we believe your financial data belongs strictly to you. PaisaLens is built from the ground up with a **private-by-default, local-first philosophy**. 

> [!IMPORTANT]
> **Core Guarantee: Local Storage & Local Processing Only**  
> All of your financial transaction records, account hints, budgets, categories, raw SMS logs, and AI conversation histories are stored and processed **exclusively on your physical device in local sandboxed storage**. Your financial data is **never** uploaded to, synchronized with, or stored on remote cloud servers.

---

## 1. Zero Account & Zero Cloud Data Collection

PaisaLens does not require user registration, account creation, or login credentials. 

- **No Personal Identifiers Collected:** We do not collect or store your name, email address, phone number, passwords, or government identification.
- **No Cloud Database:** We do not operate remote databases storing your income, expenses, bank balances, or transaction history.
- **No Data Monetization:** We never track your personal activity across third-party websites or sell your financial data to advertisers, data brokers, or financial institutions.

---

## 2. SMS Permission & Ingestion Scope

PaisaLens requests access to SMS permissions (`android.permission.READ_SMS` and `android.permission.RECEIVE_SMS`) to automate financial tracking.

### A. Purpose of SMS Access
When granted, SMS permissions allow PaisaLens to detect incoming bank alerts, UPI notifications, card transaction updates, and bill payment reminders. The app extracts key fields such as transaction amount, merchant or payee name, date, and masked account hints.

### B. 100% On-Device Processing
- Raw SMS content is parsed **entirely on your device**.
- Your SMS messages are **never** transmitted over the internet, backed up to external cloud services, or accessible by third parties.

### C. Using PaisaLens Without SMS Permission
**SMS permissions are completely optional.** 
If you choose not to grant SMS permissions (or revoke them in Android Settings), PaisaLens remains **100% functional** as a complete manual financial tracking tool. You can manually log income, enter transactions, manage categories, set budgets, and view spending analytics without enabling SMS access.

### D. In-App SMS Toggle
Even when Android SMS permission is granted, you can toggle **SMS Capture ON or OFF** at any time directly within **Settings -> Capture**.

---

## 3. On-Device Artificial Intelligence (AI) Processing

PaisaLens includes optional on-device AI features powered by local Large Language Models (such as LiteRT-LM / Gemma).

### A. Local AI Execution
- **Zero Cloud AI Transfers:** All AI inference, smart category detection, and natural language spending chat run **strictly on your device's hardware**.
- Your queries, spending summaries, and financial records are **never** sent to cloud AI services (e.g., OpenAI, Google Cloud Vertex, or remote LLM APIs).

### B. Optional AI Functionality & Rule-Based Fallback
- **AI is 100% Optional:** AI features remain disabled until you explicitly accept the AI Disclosure screen.
- **Fallback Mode:** If AI is disabled or no local AI model file is downloaded, PaisaLens automatically falls back to an **on-device rule/grammar-based parser** for SMS extraction, or allows standard manual logging.
- **User Control:** You can toggle On-Device AI on or off at any time, delete the downloaded AI model files (`.task` / `.litertlm`) from device storage to free up disk space, or reset AI preferences in Settings.

### C. AI Model Weight Downloads
If you choose to use local AI features, the app may download AI model weights over secure HTTPS endpoints (e.g., Cloudflare Workers or Hugging Face repository mirrors). This network request downloads static model binaries directly to your app's local storage; **no user data or device telemetry is transmitted** during this download.

---

## 4. Crash Reporting, Technical Telemetry & Opt-Out

To ensure app stability and fix technical bugs, PaisaLens integrates **Firebase Crashlytics** (provided by Google LLC).

### A. What Crashlytics Collects
When an unexpected application crash or critical runtime error occurs, Firebase Crashlytics collects minimal, anonymized technical diagnostic data:
- Application stack traces and failure error codes
- Device hardware specifications (e.g., CPU architecture, total RAM)
- Operating system version (e.g., Android 14)
- App build variant and timestamp of crash

### B. Strict Data Exclusions
Firebase Crashlytics is **strictly restricted** from receiving any personal or financial user data. **NO** transaction records, amounts, bank names, SMS body text, user profile names, or AI chat logs are ever transmitted to Firebase Crashlytics.

### C. User Opt-Out Control
Crash reporting is completely user-controlled. You can **opt out** and disable Firebase Crashlytics collection at any time in **Settings -> Privacy & Safety**.

---

## 5. Summary of Android Permissions & User Controls

| Permission / Feature | Android System Name | Purpose | Processing & Storage Scope | User Opt-Out / Control |
| :--- | :--- | :--- | :--- | :--- |
| **SMS Reading** | `READ_SMS`, `RECEIVE_SMS` | Detect transaction & bill alerts | **On-device only**. Never sent to servers. | **Optional**. Grant/deny via Android or toggle "SMS Capture" in Settings. |
| **On-Device AI** | Local LLM weights | Spending insights & natural language query | **On-device only**. Runs locally on device hardware. | **Optional**. Toggle off in Settings; delete local model file anytime. |
| **Crash Telemetry** | Firebase Crashlytics | Identify software crashes & bugs | **Anonymized stack traces only**. Zero financial data. | **Optional**. Toggle off crash reporting in Settings. |
| **Notifications** | `POST_NOTIFICATIONS` | Deliver bill reminders & download progress | **Local device display only**. | **Optional**. Enable/disable via Android Notification settings. |
| **Internet Access** | `INTERNET` | Download local AI models & send crash traces | Used strictly for HTTPS downloads & crash traces. | Model downloads are optional; crash traces can be opted out. |
| **Foreground Service** | `FOREGROUND_SERVICE` | Reliable model downloads & background cleanup | Local background execution only. | Controlled via Android WorkManager task queue. |

---

## 6. Data Storage, Retention, Export, and Erasure Rights

Because all data resides locally on your device, you have complete sovereignty over your financial records.

### A. Local Storage Architecture
All transactions, category configurations, budgets, and settings are saved in a sandboxed SQLite database (`paisa_lens.db`) and DataStore preferences on your Android device.

### B. Configurable Data Retention
You can customize how long transaction records are stored on your device before automatic pruning:
- Navigate to **Settings -> Data & Backup -> Auto-delete transaction data**.
- Available retention options: **1 Month**, **3 Months**, **6 Months**, **12 Months**, or **Keep Forever** (default).
- PaisaLens also runs a periodic background maintenance task (every 3 days when charging) to clean up stale temporary cache files and converted payment logs.

### C. Data Export & Encryption Backups
- **CSV Export:** Export your complete transaction history to standard `.csv` files stored in your phone's local storage.
- **Offline Local Backups:** Create `.paisalens` backup files to migrate your data or restore records locally on a new device.

### D. Complete One-Click Data Erasure
You can erase all your data at any time:
- Navigate to **Settings -> Data Controls -> Delete All Data**.
- Confirming this action instantly wipes the local SQLite database, clears preferences, and deletes cached AI models from your device.

---

## 7. Security Safeguards

We enforce robust security practices to protect your local data:
- **App Sandboxing:** Android's operating system sandboxes PaisaLens, preventing other standard applications from reading PaisaLens's local database.
- **Disabled Cloud Backup Defaults:** By default, automated Android cloud operating system backups (`allowBackup="false"`) are disabled to prevent unencrypted cloud sync of your local financial database to third-party cloud drives.

---

## 8. Financial Disclaimer

PaisaLens is an informational expense tracking and data organization utility. **PaisaLens does not provide financial, investment, tax, legal, accounting, credit, loan, or insurance advice.** Any summaries, visual charts, or AI-generated answers are provided strictly for personal organizational purposes. Users should verify important financial details independently.

---

## 9. Children's Privacy

PaisaLens is not directed toward children under the age of 13 (or under 16 in certain legal jurisdictions). We do not knowingly collect personal data from children. Since the application operates entirely offline on local device storage, no data from children is transmitted to us.

---

## 10. Compliance with International Privacy Laws

PaisaLens is designed to align with global privacy frameworks, including:
- **General Data Protection Regulation (GDPR)** (EU/UK)
- **California Consumer Privacy Act (CCPA / CPRA)** (USA)
- **Digital Personal Data Protection Act, 2023 (DPDP Act)** (India)

Under these privacy laws, you possess rights to access, port, restrict, and delete your data. Because PaisaLens stores all data locally on your device, you exercise these rights directly through the in-app controls (Export, Auto-Delete, Delete All Data).

---

## 11. Changes to This Privacy Policy

We may update our Privacy Policy from time to time to reflect changes in functionality or legal requirements. Any revisions will be published on our web page with an updated "Last Updated" date.

---

## 12. Contact Us

If you have questions, feedback, or inquiries regarding this Privacy Policy or your data privacy in PaisaLens, please contact us at:

- **Email:** privacy@paisalens.app  
- **GitHub Repository:** [https://github.com/outliers/paisa-lens](https://github.com/outliers/paisa-lens)  
- **Developer:** Outliers Team  
