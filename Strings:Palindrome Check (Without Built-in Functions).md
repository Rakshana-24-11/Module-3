# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```
s = "google"
rev = s[::-1]
if s == rev:
    print("Palindrome")
else:
    print("Not a Palindrome")
```
## Output
<img width="373" height="121" alt="{E7149164-2B15-49FF-A1FD-B28B0A291CD6}" src="https://github.com/user-attachments/assets/fdf6c2e2-1340-49ff-8d9a-a49fd1240d9b" />

## Result
The Python program to check whether a given string is a palindrome using string slicing was executed successfully and the output was verified.
