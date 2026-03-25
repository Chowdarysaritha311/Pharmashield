# 🛡️ PharmaShield — Prescription Fraud & Drug Abuse Detection System

> A web-based healthcare security system that detects prescription fraud in real-time using rule-based anomaly scoring — identifying duplicate refills, abnormal dosages, unverified doctors, and high-frequency abuse patterns.

---

## 📌 Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Fraud Detection Engine](#fraud-detection-engine)
- [Getting Started](#getting-started)
- [Demo Credentials](#demo-credentials)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)
- [Future Scope](#future-scope)
- [Authors](#authors)
- [License](#license)

---

## 📖 About the Project

PharmaShield is a smart, lightweight fraud detection system built for pharmacies, hospitals, and healthcare clinics. It was developed as a Mini Project focused on **cybersecurity in healthcare**.

The system verifies prescription authenticity, detects forged doctor identities, prevents duplicate refills, and flags controlled substance abuse — all without requiring complex AI/ML infrastructure, making it deployable by small and medium healthcare organizations.

> 📄 Based on the research paper: *"PharmaShield: Fraud Prescription and Drug Abuse Detection System"*

---

## ✨ Features

### 🔐 Authentication & Access Control
- Secure login and registration system
- Role-based access: **Admin**, **Doctor**, **Pharmacist**
- Session management with credential validation

### 📊 Real-Time Dashboard
- Live statistics: total prescriptions, fraud alerts, verified count, active patients
- Weekly fraud trend chart
- Recent alerts feed and activity log

### 🔍 Fraud Detection Engine (Automatic)
- **Duplicate Detection** — flags same drug prescribed within 7 days
- **Controlled Substance Threshold Check** — validates dosage against drug-specific limits (Alprazolam, Oxycodone, Diazepam, Tramadol, etc.)
- **High-Frequency Prescription Alert** — flags 3+ prescriptions for same patient in 7 days
- **Identity Verification** — cross-checks doctor license validity and pharmacy status
- **Quantity Abuse Detection** — flags unusually large dispensing quantities
- **Fraud Risk Score (0–100)** — color-coded severity levels: Low / Medium / High / Critical

### 📋 Prescription Management
- Add, view, verify, and delete prescriptions
- Search and filter by patient, doctor, drug, or status
- Inline risk score bars with flag indicators
- One-click verification workflow

### 🚨 Fraud Alerts Panel
- Categorized fraud view with filters: Duplicate Rx, Abnormal Dosage, High Frequency, Identity Mismatch
- Detailed alert cards with evidence summary
- Quick-clear actions for pharmacist review

### 👥 Patient, Doctor & Pharmacy Management
- Complete CRUD for patient records (DOB, blood type, allergies, history)
- Doctor registry with license verification and status toggling
- Pharmacy network with dispense counts and fraud alert tracking

### 📈 Reports & Audit
- Fraud breakdown by category (bar chart)
- Top flagged pharmacies
- Export prescriptions as **CSV**
- Export audit log as **TXT**

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, JavaScript (Vanilla) |
| Fonts | Google Fonts (Syne, DM Sans, JetBrains Mono) |
| Data Storage | `localStorage` (browser-based, no backend required) |
| Backend (Reference) | PHP + MySQL (as described in research paper) |
| Server (Reference) | XAMPP (Apache + phpMyAdmin) |

> The current implementation is a fully functional **client-side** version using `localStorage` for data persistence, making it zero-dependency and instantly deployable.

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────┐
│              PharmaShield               │
├──────────────┬──────────────────────────┤
│   Frontend   │   HTML + CSS + JS        │
│              │   Syne / DM Sans Fonts   │
├──────────────┼──────────────────────────┤
│   Logic      │   Fraud Detection Engine │
│              │   Rule-Based Anomaly     │
│              │   Scoring System         │
├──────────────┼──────────────────────────┤
│   Storage    │   localStorage / MySQL   │
│              │   (Patient, Doctor,      │
│              │    Pharmacy, Rx, Users)  │
└──────────────┴──────────────────────────┘
```

**Three-Tier Architecture (Full Stack Reference):**
- **Presentation Layer** — HTML/CSS/JS frontend
- **Application Layer** — PHP backend with session management, fraud logic
- **Data Layer** — MySQL database managed via phpMyAdmin

---

## 🧠 Fraud Detection Engine

The fraud scoring engine analyzes every prescription and computes a **Risk Score (0–100)**:

| Flag Type | Trigger Condition | Score Added |
|-----------|------------------|-------------|
| `identity` | Unverified or unknown doctor | +40 |
| `identity` | Suspended or unknown pharmacy | +30 |
| `duplicate` | Same drug for same patient within 7 days | +35 |
| `frequency` | 3+ prescriptions for same patient in 7 days | +20 |
| `dosage` | Controlled substance exceeds dose threshold | +25 |
| `quantity` | Quantity > 60 units | +15 |
| `quantity` | Quantity > 90 units | +20 (additional) |

**Risk Levels:**

| Score Range | Level | Action |
|-------------|-------|--------|
| 0 – 24 | 🟢 Low | Auto-verified |
| 25 – 49 | 🟡 Medium | Flagged for review |
| 50 – 74 | 🟠 High | Flagged, alert generated |
| 75 – 100 | 🔴 Critical | Blocked, urgent alert |

**Controlled Substance Dose Thresholds:**

| Drug | Max Safe Dose (mg) |
|------|--------------------|
| Alprazolam | 1 mg |
| Diazepam | 10 mg |
| Oxycodone | 5 mg |
| Tramadol | 50 mg |
| Codeine | 30 mg |
| Morphine | 10 mg |
| Fentanyl | 25 mg |

---

## 🚀 Getting Started

### Option 1 — Open Directly (No Setup Required)

1. Download `pharmashield.html`
2. Open it in any modern browser (Chrome, Firefox, Edge)
3. Login with the demo credentials below
4. That's it — fully functional!

### Option 2 — Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/PharmaShield.git
cd PharmaShield
# Open pharmashield.html in your browser
```

### Option 3 — GitHub Pages (Live Demo)

Enable GitHub Pages in your repository settings (Settings → Pages → Deploy from branch: `main`) and share the live URL.

---

## 🔑 Demo Credentials

| Role | Email | Password |
|------|-------|----------|
| Administrator | admin@pharmashield.com | admin123 |
| Doctor | doctor@hospital.com | doctor123 |
| Pharmacist | pharma@rx.com | pharma123 |

> **Note:** All data is stored in the browser's `localStorage`. Clearing browser data will reset the system to seed data.

---

## 📁 Project Structure

```
PharmaShield/
│
├── pharmashield.html        # Main application (single-file)
├── README.md                # Project documentation
└── docs/
    └── MINI_PROJECT.docx    # Research paper / project report
```

---

## 📸 Screenshots

### Dashboard
> Live stats, fraud trend chart, recent alerts, and activity log

### Prescriptions
> Full prescription list with fraud score bars and filter controls

### Fraud Alerts
> Categorized high-risk prescriptions with detailed evidence cards

### Add Prescription
> Real-time fraud analysis triggered on submission

---

## 🔮 Future Scope

- [ ] **Production Blockchain** — Migrate from demo to Hyperledger Fabric for tamper-evident audit trails
- [ ] **Advanced Graph Analytics** — Neo4j integration for prescription ring detection
- [ ] **PKI & Digital Signatures** — Strong identity verification for e-prescriptions
- [ ] **Federated Learning** — Cross-pharmacy fraud intelligence sharing with privacy preservation
- [ ] **Mobile App** — React Native companion app for on-the-go alerts
- [ ] **NLP Integration** — OCR + NLP for scanning and parsing physical prescription documents
- [ ] **HIPAA / GDPR Compliance Module** — Regulatory audit-ready export system
- [ ] **ML-based Scoring** — Upgrade from rule-based to Random Forest / XGBoost model
- [ ] **Real PHP + MySQL Backend** — Full server-side deployment on XAMPP / cloud

---

## 👨‍💻 Authors

Developed as part of a Mini Project on **Cybersecurity in Healthcare**.

| Name | Role |
|------|------|
| *(Your Name)* | Developer & Researcher |
| *(Team Member)* | Developer & Researcher |

> *Department of Computer Science & Engineering*
> *[Your College Name], [Year]*

---

## 📚 References

1. Bauder & Khoshgoftaar (2018) — Healthcare fraud detection using Random Forest
2. Khan et al. (2021) — Secure authentication and audit trails in healthcare systems
3. OWASP — SQL Injection and Broken Authentication prevention
4. NHCAA — National Health Care Anti-Fraud Association estimates
5. Wheeler & Aitken (2000) — Multiple algorithms for fraud detection

---

## 📄 License

This project is submitted as an academic mini project and is available for educational use.

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

<div align="center">
  <strong>🛡️ PharmaShield — Protecting patients. Securing prescriptions.</strong>
</div>
