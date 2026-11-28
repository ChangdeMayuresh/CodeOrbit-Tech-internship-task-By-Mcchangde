# 📜 Task 2: Source Code & Walkthrough (`caesar_cipher.py`)

## 💻 Complete Python Source Code

```python
def caesar_cipher(text, shift, mode="encrypt"):
    if mode == "decrypt":
        shift = -shift

    transformed = []
    for char in text:
        if char.isupper():
            shifted_code = (ord(char) - ord("A") + shift) % 26 + ord("A")
            transformed.append(chr(shifted_code))
        elif char.islower():
            shifted_code = (ord(char) - ord("a") + shift) % 26 + ord("a")
            transformed.append(chr(shifted_code))
        else:
            transformed.append(char)

    return "".join(transformed)


def main():
    print("=== Caesar Cipher Encryption & Decryption Tool ===")
    message = input("Enter the message: ")

    try:
        shift_key = int(input("Enter the shift key (e.g., 3): "))
    except ValueError:
        print("Invalid input. Please enter a whole number for the shift key.")
        return

    encrypted_text = caesar_cipher(message, shift_key, mode="encrypt")
    decrypted_text = caesar_cipher(encrypted_text, shift_key, mode="decrypt")

    print("\n--- Results ---")
    print(f"Original Text  : {message}")
    print(f"Shift Key      : {shift_key}")
    print(f"Encrypted Text : {encrypted_text}")
    print(f"Decrypted Text : {decrypted_text}")


if __name__ == "__main__":
    main()
```

---

## 🔍 Function Breakdown
- **`caesar_cipher(text, shift, mode="encrypt")`**:
  - Negates `shift` automatically when `mode == "decrypt"`.
  - Preserves uppercase and lowercase formatting independently while leaving spaces, numbers, and symbols intact.
- **`main()`**:
  - Prompts the user for a plaintext message and integer shift key (with `ValueError` validation).
  - Encrypts the plaintext and immediately decrypts the ciphertext to verify round-trip accuracy.

---

## 🖥️ Sample Output
```text
=== Caesar Cipher Encryption & Decryption Tool ===
Enter the message: CodeOrbit Cyber Security 2026!
Enter the shift key (e.g., 3): 5

--- Results ---
Original Text  : CodeOrbit Cyber Security 2026!
Shift Key      : 5
Encrypted Text : HtiwTwgny Hdgjw Xjhzwnyd 2026!
Decrypted Text : CodeOrbit Cyber Security 2026!
```
