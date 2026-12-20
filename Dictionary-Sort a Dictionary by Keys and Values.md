# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
my_dict = {'b': 'banana', 'a': 'apple', 'd': 'orange', 'c': 'cherry'}

sort_keys = dict(sorted(my_dict.items()))

sort_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

print("Original Dictionary:", my_dict)
print("Sorted by Keys:", sort_keys)
print("Sorted by Values:", sort_values)
```

## Sample Output
<img width="1022" height="137" alt="image" src="https://github.com/user-attachments/assets/bbe3534e-58c4-4401-8b0d-4baaa9eda4f9" />


## Result
Thus, the Python program to sort a dictionary by keys and values in alphabetical order was executed successfully.

