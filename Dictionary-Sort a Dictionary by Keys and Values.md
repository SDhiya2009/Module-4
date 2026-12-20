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
sample_dict = {
    "banana": "yellow",
    "apple": "red",
    "cherry": "crimson",
    "date": "brown",
}

sorted_by_keys = dict(sorted(sample_dict.items()))
sorted_by_values = dict(sorted(sample_dict.items(), key=lambda item: item[1]))

print("Original dictionary:", sample_dict)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
```

## Sample Output
```
Original dictionary: {'banana': 'yellow', 'apple': 'red', 'cherry': 'crimson', 'date': 'brown'}
Sorted by keys: {'apple': 'red', 'banana': 'yellow', 'cherry': 'crimson', 'date': 'brown'}
Sorted by values: {'date': 'brown', 'cherry': 'crimson', 'apple': 'red', 'banana': 'yellow'}
```

## Result
The program defines a dictionary and sorts its entries alphabetically by keys and by values using sorted() and dict(), displaying the original and sorted dictionaries.
