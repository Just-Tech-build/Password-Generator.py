# Password-Generator.py
this is my first project
import random
import string

length = int(input("Password generator:"))

chars = (
    string.ascii_letters +
    string.digits +
    string.punctuation
)

password = "".join(
    random.choice(chars)
    for _ in range(length)
)

print("Generate Password:")
print(password)
