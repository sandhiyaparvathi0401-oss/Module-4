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
~~~
f = open("story.txt", "w")

f.write("The sun rises in the east.\n")
f.write("A beautiful morning.\n")
f.write("Trees are green.\n")
f.write("Today is a sunny day.\n")
f.write("Birds are singing.\n")

f.close()

count = 0

f = open("story.txt", "r")

for line in f:
    if not line.startswith('T'):
        count += 1

print(count)

f.close()

~~~
## Output
<img width="1015" height="100" alt="image" src="https://github.com/user-attachments/assets/e886fffe-69f9-4aa9-a5f0-736658070cde" />

## Result




 Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.
