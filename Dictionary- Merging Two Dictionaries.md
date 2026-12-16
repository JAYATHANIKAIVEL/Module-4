## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
dict1 = {'a': 10, 'b': 20, 'c': 30}
dict2 = {'c': 40, 'd': 50, 'e': 60}

def merge(d1, d2):
    return {**d1, **d2}

result = merge(dict1, dict2)
print(result)
```

## Output

<img width="563" height="98" alt="image" src="https://github.com/user-attachments/assets/a92c5d0d-7981-495b-958a-24fad6eccbed" />


## Result
Successfully wrote a Python program that merges **two dictionaries** and combines their key-value pairs.
