# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
count = 0

try:
    with open("story.txt", "r") as f:
        for line in f:
            if not line.startswith('T'):
                count += 1

    print("Number of lines:", count)

except FileNotFoundError:
    print("File not found. Please check the file name.")
```

## Output
<img width="736" height="102" alt="image" src="https://github.com/user-attachments/assets/5cc41a81-142b-4c96-9d81-d920921ef99a" />


## Result
Thus, the Python program to count lines that do not start with 'T' was executed with proper exception handling using try-except.

