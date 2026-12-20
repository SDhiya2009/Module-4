# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
he program uses a try-except block to catch an IndexError when accessing an out-of-range index in list1 and prints "You're out of list range" instead of terminating with an unhandled error.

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

with open("story.txt", "r") as file:
    for line in file:
        if not line.startswith("T"):
            count += 1

print("Number of lines not starting with 'T':", count)
```


## Output
```
Number of lines not starting with 'T': 2
```


## Result
The program reads story.txt line by line, increments a counter for each line that does not begin with 'T', and prints the total count.

