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
d = {'c': 'apple', 'a': 'mango', 'b': 'banana'}

sorted_keys = dict(sorted(d.items()))
sorted_values = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original dictionary:", d)
print("Sorted by keys:", sorted_keys)
print("Sorted by values:", sorted_values)

## Sample Output
Original dictionary: {'c': 'apple', 'a': 'mango', 'b': 'banana'}
Sorted by keys: {'a': 'mango', 'b': 'banana', 'c': 'apple'}
Sorted by values: {'c': 'apple', 'b': 'banana', 'a': 'mango'}
## Result
The program successfully sorts a dictionary alphabetically by keys and values using sorted() and dict().
