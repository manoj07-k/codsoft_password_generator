# codsoft_password_generator

import random
import string

print("===================================")
print("      PASSWORD GENERATOR")
print("===================================")

# User enters password length
length = int(input("Enter password length: "))

# Characters used in password
characters = string.ascii_letters + string.digits + string.punctuation

# Generate password
password = ""

for i in range(length):
    password += random.choice(characters)

# Display password
print("\nGenerated Password:", password)

# -------------------------------
# Check Password Strength
# -------------------------------

strength = 0

# Length check
if len(password) >= 8:
    strength += 1

if len(password) >= 12:
    strength += 1

# Uppercase letter check
for char in password:
    if char.isupper():
        strength += 1
        break

# Lowercase letter check
for char in password:
    if char.islower():
        strength += 1
        break

# Number check
for char in password:
    if char.isdigit():
        strength += 1
        break

# Symbol check
symbols = string.punctuation

for char in password:
    if char in symbols:
        strength += 1
        break

# Final result
print("\nPassword Strength:")

if strength <= 2:
    print("Weak Password")

elif strength <= 4:
    print("Medium Password")

else:
    print("Strong Password")
