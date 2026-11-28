# 🔑 Task 2: Caesar Cipher Encryption Tool — Explanation

## 📌 Objective
Create a Python program that implements the classic **Caesar Cipher** symmetric substitution algorithm, allowing the user to specify a custom integer shift key and clearly displaying both the encrypted ciphertext and decrypted plaintext.

---

## 🧠 Core Cryptography Concepts
The Caesar Cipher is a foundational **monoalphabetic substitution cipher** in which each letter in the plaintext is shifted a fixed number of positions down or up the alphabet:
- **Encryption Formula:** $E(x) = (x + k) \bmod 26$
- **Decryption Formula:** $D(x) = (x - k) \bmod 26$

Where $x$ is the 0-indexed alphabetical position (`0–25`) and $k$ is the integer shift key. While modern systems use strong ciphers like AES-256, understanding Caesar Cipher introduces key cryptographic principles including **symmetric keys**, **modular wrap-around arithmetic**, and **character encoding (`ASCII`)**.

---

## ⚙️ How It Works
- Uppercase (`A–Z`) and lowercase (`a–z`) characters are normalized to `0–25` using `ord(char) - ord('A')` or `ord('a')`.
- The shift key is applied using modulo `26` (`% 26`) so shifts beyond `'Z'` or `'z'` wrap cleanly back to `'A'` or `'a'`.
- Non-alphabetic characters (spaces, digits, punctuation) are preserved unchanged.
- Decryption reverses the process by negating the shift value (`-shift`).

---

## 🚀 How to Run
```bash
python3 caesar_cipher.py
```
