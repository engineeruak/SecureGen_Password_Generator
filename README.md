# SecureGen_Password_Generator
"""
SecureGen – Advanced Password Generator
Run: python 03_SecureGen_Password_Generator.py
Uses Python's secrets module for secure random choices.
"""
import secrets
import string


def generate_password(length, use_lower, use_upper, use_digits, use_symbols):
    pools = []
    if use_lower:
        pools.append(string.ascii_lowercase)
    if use_upper:
        pools.append(string.ascii_uppercase)
    if use_digits:
        pools.append(string.digits)
    if use_symbols:
        pools.append("!@#$%^&*()-_=+[]{};:,.?/")

    if not pools:
        raise ValueError("Select at least one character type.")
    if length < len(pools):
        raise ValueError(f"Length must be at least {len(pools)} for the selected options.")

    # Guarantee at least one character from every selected category.
    password_chars = [secrets.choice(pool) for pool in pools]
    all_chars = "".join(pools)
    password_chars.extend(secrets.choice(all_chars) for _ in range(length - len(password_chars)))

    # Securely shuffle the result.
    for i in range(len(password_chars) - 1, 0, -1):
        j = secrets.randbelow(i + 1)
        password_chars[i], password_chars[j] = password_chars[j], password_chars[i]

    return "".join(password_chars)


def ask_yes_no(prompt):
    return input(prompt + " (y/n): ").strip().lower() == "y"


def main():
    print("=" * 44)
    print("       SecureGen – Password Generator")
    print("=" * 44)
    try:
        length = int(input("Password length (minimum 4): "))
        password = generate_password(
            length,
            ask_yes_no("Include lowercase letters?"),
            ask_yes_no("Include uppercase letters?"),
            ask_yes_no("Include numbers?"),
            ask_yes_no("Include symbols?"),
        )
        print("\nGenerated password:", password)
        print("Tip: Store passwords in a reputable password manager.")
    except ValueError as error:
        print("Error:", error)


if __name__ == "__main__":
    main()
