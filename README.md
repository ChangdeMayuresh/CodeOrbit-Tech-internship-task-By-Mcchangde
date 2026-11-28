# Cyber Security Internship — CodeOrbit Tech

Welcome to my project repository for the **1-Month Cyber Security Internship** at **CodeOrbit Tech** (`@CodeOrbitTech`). This repository contains hands-on, beginner-friendly cybersecurity tools and awareness deliverables covering password security, classical cryptography, and phishing detection.

---

## Repository Structure

```text
CodeOrbit_CyberSecurityInternship/
├── password_checker.py                     # Task 1: Password Strength Checker
├── caesar_cipher.py                        # Task 2: Caesar Cipher Encryption & Decryption Tool
├── Phishing_Email_Identifier_Task3.pptx    # Task 3: Phishing Email Identifier Slide Deck
└── README.md                               # Project Documentation
```

---

## Tasks Overview

### Task 1: Password Strength Checker (`password_checker.py`)
A lightweight Python CLI utility built using pure string operations (zero external dependencies) that evaluates password complexity and guides users on strengthening weak credentials.
* **Checks Performed:** Minimum length (8+ characters), uppercase letters (`A–Z`), lowercase letters (`a–z`), digits (`0–9`), and special characters (`!@#$%^&*`, etc.).
* **Output:** Classifies passwords as **WEAK**, **MODERATE**, or **STRONG** and lists actionable tips for any missing criteria.

**How to Run:**
```bash
python password_checker.py
```

---

### Task 2: Caesar Cipher Encryption Tool (`caesar_cipher.py`)
A Python implementation of the classical Caesar Cipher substitution algorithm that demonstrates how shift-based encryption and decryption work while preserving spaces, digits, and punctuation.
* **Features:** Supports custom integer shift keys, handles both uppercase and lowercase characters with wrap-around modulo arithmetic, and displays original, encrypted, and decrypted text side by side.

**How to Run:**
```bash
python caesar_cipher.py
```

---

### Task 3: Phishing Email Identifier (`Phishing_Email_Identifier_Task3.pptx`)
An 8-slide cybersecurity awareness presentation and email audit report designed to help users identify social engineering attacks before clicking malicious links or attachments.
* **Highlights:**
  * Overview of psychological triggers and technical deception used in phishing.
  * A **6-Point Phishing Identification Checklist** (spoofed domains, artificial urgency, masked/shortened URLs, generic greetings, sensitive data requests, and risky attachments).
  * Detailed red-flag audits of **3 phishing email samples** (Fake Bank KYC Alert, Fake IT Password Expiry, Fake Courier Fee Notice) alongside **1 legitimate security alert** (GitHub SSH key notice) for comparison.
  * Actionable best practices for staying protected.

---

## Prerequisites
* **Python 3.6+** (for Tasks 1 and 2 — uses only Python's standard built-in functions).
* Microsoft PowerPoint, LibreOffice Impress, or Google Slides (to view Task 3).

---

## Author & Acknowledgment
* **Intern:** Mayuresh Chandrakant Changde
* **Program:** Cyber Security Internship (1-Month Track)
* **Organization:** [CodeOrbit Tech](https://www.codeorbittech.in) (`@CodeOrbitTech`)
