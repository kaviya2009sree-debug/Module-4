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
import io

f = io.StringIO("The sun rose early.\nBirds were singing.\nTall trees swayed.\nA cool breeze blew.\nThe day began.\n")

count = 0

for line in f:
    if not line.startswith('T'):
        count += 1

print("Number of lines not starting with 'T':", count)

```


## Output
<img width="446" height="36" alt="image" src="https://github.com/user-attachments/assets/ad06fddd-3191-42ee-8b3a-3851531db696" />

## Result
Thus, the Python program to count the number of lines in a text file that do not start with the letter 'T' was written and executed successfully.
