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
~~~
dictionary = {
    'b': 'banana',
    'a': 'apple',
    'd': 'orange',
    'c': 'grapes'
}

sort_by_keys = dict(sorted(dictionary.items()))
sort_by_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))
print("Original Dictionary:", dictionary)
print("Dictionary sorted by keys:", sort_by_keys)
print("Dictionary sorted by values:", sort_by_values)

~~~
## Sample Output
<img width="1027" height="210" alt="image" src="https://github.com/user-attachments/assets/bd8f8de6-6779-4c81-a89e-28c096870c75" />

## Result



A Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order
