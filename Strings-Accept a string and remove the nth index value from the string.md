# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
```
def remove(s):
    n = int(input("Enter the index to remove: "))
    a = ""
    for i in range(len(s)):
        if i != n:
            a = a + s[i]
    return a

text = input("Enter a string: ")
print(remove(text))
```
## Output
<img width="404" height="177" alt="{65223977-2955-45A2-A158-3C0D73AEA1D0}" src="https://github.com/user-attachments/assets/f3eec416-25ab-4bba-9675-47d08efadeed" />

## Result
The Python program to remove the character at a specified index from a given string was executed successfully and the output was verified.
