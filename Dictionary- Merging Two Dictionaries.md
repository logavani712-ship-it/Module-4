## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

dict1 = {'a': 10, 'b': 20}
dict2 = {'b': 30, 'c': 40}

def merge(d1, d2):
    return {**d1, **d2}

print("Merged dictionary:", merge(dict1, dict2))

## Output
Merged dictionary: {'a': 10, 'b': 30, 'c': 40}
## Result
The program successfully merges two dictionaries using the ** unpacking operator. For duplicate keys, the value from dict2 overwrites the value from dict1.
