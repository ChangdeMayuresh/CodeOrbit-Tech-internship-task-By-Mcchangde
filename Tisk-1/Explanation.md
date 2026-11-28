# 🔐 Task 1: Password Strength Checker — Explanation

## 📌 Objective
Build a lightweight Python command-line utility using pure string operations (with zero external dependencies) that evaluates the strength of a user-entered password and provides clear, actionable recommendations to strengthen weak passwords.

---

## 🧠 Core Cybersecurity Concepts
Weak or predictable passwords remain one of the leading causes of unauthorized account access via brute-force and dictionary attacks. A resilient password enforces **character-set diversity** and **minimum length** to expand the keyspace an attacker must search:
1. **Minimum Length (`>= 8` characters):** Prevents rapid brute-force cracking.
2. **Uppercase Letters (`A–Z`):** Expands alphabetic combinations.
3. **Lowercase Letters (`a–z`):** Adds baseline character entropy.
4. **Numeric Digits (`0–9`):** Breaks dictionary-only word patterns.
5. **Special Characters (`!@#$%...`):** Significantly increases resistance against rainbow-table and hybrid attacks.

---

## ⚙️ How It Works
- The program reads a password string from standard input (`input()`).
- It evaluates five boolean conditions using Python's built-in string methods (`len()`, `.isupper()`, `.islower()`, `.isdigit()`, and membership lookup `in`).
- Each satisfied rule contributes `1` point toward a maximum score of `5`:
  - **5 / 5:** `STRONG`
  - **3–4 / 5:** `MODERATE`
  - **0–2 / 5:** `WEAK`
- For every missing rule, a targeted improvement suggestion is appended and printed to guide the user.

---

## 🚀 How to Run
```bash
python3 password_checker.py
```
