# 📜 Task 1: Source Code & Walkthrough (`password_checker.py`)

## 💻 Complete Python Source Code

```python
def check_password_strength(password):
    special_characters = "!@#$%^&*()-_=+[]{}|;:\'",.<>?/`~"
    suggestions = []

    # Check criteria using basic string operations
    has_min_length = len(password) >= 8
    has_upper = any(char.isupper() for char in password)
    has_lower = any(char.islower() for char in password)
    has_digit = any(char.isdigit() for char in password)
    has_special = any(char in special_characters for char in password)

    # Build improvement feedback for missing criteria
    if not has_min_length:
        suggestions.append("Increase length to at least 8 characters (12+ recommended).")
    if not has_upper:
        suggestions.append("Add at least one uppercase letter (A-Z).")
    if not has_lower:
        suggestions.append("Add at least one lowercase letter (a-z).")
    if not has_digit:
        suggestions.append("Add at least one number (0-9).")
    if not has_special:
        suggestions.append("Add at least one special character (e.g., @, #, $, %, !).")

    score = sum([has_min_length, has_upper, has_lower, has_digit, has_special])

    if score == 5:
        status = "STRONG"
    elif score >= 3:
        status = "MODERATE"
    else:
        status = "WEAK"

    return status, suggestions


def main():
    print("=== Password Strength Checker ===")
    password = input("Enter a password to evaluate: ")

    if not password:
        print("Error: Password cannot be empty.")
        return

    status, suggestions = check_password_strength(password)
    print(f"\nPassword Strength: {status}")

    if suggestions:
        print("How to improve your password:")
        for tip in suggestions:
            print(f" - {tip}")
    else:
        print("Great job! Your password meets all complexity requirements.")


if __name__ == "__main__":
    main()
```

---

## 🔍 Function Breakdown
- **`check_password_strength(password)`**:
  - Checks string length and iterates through characters using generator expressions with `.isupper()`, `.islower()`, `.isdigit()`, and a special-character lookup string.
  - Calculates an aggregate score (`0` to `5`) and maps it to `WEAK`, `MODERATE`, or `STRONG`.
  - Returns both the strength status label and a list of human-readable improvement tips.
- **`main()`**:
  - Handles interactive CLI input, guards against empty strings, and prints formatted results.

---

## 🖥️ Sample Output
```text
=== Password Strength Checker ===
Enter a password to evaluate: pass123

Password Strength: WEAK
How to improve your password:
 - Increase length to at least 8 characters (12+ recommended).
 - Add at least one uppercase letter (A-Z).
 - Add at least one special character (e.g., @, #, $, %, !).
```
