---
draft: false
date: "2025-02-24T12:30:10+05:00"
title: "Section 7: Dictionaries"
linkTitle: "Dictionaries"
menuPre: ""
LastModifierDisplayName: AbuTurab
LastModifierEmail: thesajid@proton.me
collapsibleMenu: true
alwaysOpen: false
weight: 7
---

## Dictionary Data Type

A Dictionary is a mutable collection of many values. But unlike indexes for lists, indexes for dictionaries can use many different data types, not just integers. These dictionary indexes are called **keys**, and a key with its associated value is called a key-value pair.

- The dictionaries are represented with `{}.
- Store multiple pieces of data about the same thing.
- Dictionaries can still use integer values as keys, just like lists use integers for indexes, but they don't have to start at **0** and can be any number.
- It contains key-value pairs.
- The dictionary items are unordered.
- Examples: `hamb = {'name': 'Sophie', 'species': 'cat', 'age': 2}`

### Comparing Dictionaries and Lists

- Unlike lists, items in dictionaries are unordered.
- The first item in a list named `spam` would be `spam[0]`. But there is no "first" item in a dictionary.
- You can enter the key-value pairs of a dictionary in any order.
- Try to access the key, that doesn't exist in the dictionary will result in the `KeyError`, much like a list's "out-of-range" `IndexError` error message.

### Dictionary Methods`

#### Returning Keys and Values

Three dictionary methods will return list-like values of the dictionary's keys, values, or both keys and values.: `key()`, `values()`, and `items()`. The values returned by these methods are not true lists: they can't be modified and don't have an `append()` method.

But these data types (dict_keys, dict_values, and dict_items) can be used in `for` loops.

```python
>>> for k in spam.keys():
...     print(k)

color
age
>>> 'color' in spam.keys()
True
>>> 'age' not in spam.keys()
False
>>> 'red' in spam.values()
True
>>> for i in spam.items():
...     print(i)

('color', 'red')
('age', 42)
```

You can also use the `in` and `not in` operators with the dictionary value itself to check for the existence of a key. This is equivalent to using these operators with the `key()` method:

```python
>>> 'color' in spam
True
>>> 'color' in spam.keys()
True
```

#### Checking Whether a Key Exists

Checking whether a key exists in a dictionary before accessing that key's value can be tedious. Fortunately, dictionaries have a `get()` method that takes two arguments: the key of the value to retrieve and a fallback value to return if that key doesn't exist.

```py
>>> picnic_items = {'apples': 5, 'cups': 2}
>>> 'I am bringing ' + str(picnic_items.get('cups', 0)) + ' cups.'
'I am bringing 2 cups.'
>>> 'I am bringing ' + str(picnic_items.get('eggs', 0)) + ' eggs.'
'I am bringing 0 eggs.'
```

The code would have raised an error message without using `get()` method.

```py
>>> picnic_items = {'apples': 5, 'cups': 2}
>>> 'I am bringing ' + str(picnic_items['eggs']) + ' eggs.'
Traceback (most recent call last):
  File "<python-input-0>", line 1, in <module>
    'I am bringing ' + str(picnic_items['eggs']) + ' eggs.'
KeyError: 'eggs'
```

#### Setting Default Values

You'll often have to set a value in dictionary for a certain key only if that key doesn't already have a value.

```py
>>> spam = {'name': 'Pooka', 'age': 5}
>>> if 'color' not in spam:
...     spam['color'] = 'black'
...
>>> spam
{'name': 'Pooka', 'age': 5, 'color': 'black'}
```

The `setdefault()` method offers a way to do this in one line of code. The first argument is the key to check for, and the second argument is the default value to set at that key if the key doesn't exist.

```py
>>> spam = {'name': 'Pooka', 'age': 5}
>>> spam.setdefault('color', 'black')  # Sets 'color' key to 'black'
'black'
>>> spam
{'name': 'Pooka', 'age': 5, 'color': 'black'}
>>> spam.setdefault('color', 'white')  # Does nothing
'black'
>>> spam
{'name': 'Pooka', 'age': 5, 'color': 'black'}
```

If the key already exists, its value wouldn't be changed.

### Nested Dictionaries and Lists

As you model more complicated things, you may find you need dictionaries and lists that contain other dictionaries and lists. Lists are useful for holding an ordered series of values, and dictionaries are useful for associating keys with values.

```python
all_guests = {'Alice': {'apples': 5, 'pretzels': 12},
              'Bob': {'ham sandwiches': 3, 'apples': 2},
              'Carol': {'cups': 3, 'apple pies': 1}}

def total_brought(guests, item):
    num_brought = 0
  ❶ for k, v in guests.items():
      ❷ num_brought = num_brought + v.get(item, 0)
    return num_brought

print('Number of things being brought:')
print(' - Apples         ' + str(total_brought(all_guests, 'apples')))
print(' - Cups           ' + str(total_brought(all_guests, 'cups')))
print(' - Cakes          ' + str(total_brought(all_guests, 'cakes')))
print(' - Ham Sandwiches ' + str(total_brought(all_guests, 'ham sandwiches')))
print(' - Apple Pies     ' + str(total_brought(all_guests, 'apple pies')))
```

❶ Inside the loop, the string of the guest's name is assigned to `k`, and the dictionary of picnic items, they're bringing is assigned to `v`.

If the item parameter exists as a key in this dictionary, its value (the quantity) is added to `num_brought`

❷ It it doesn't exist as a key, the `get()` method returns `0` to be added to `num_brought`.

The output of the program looks like this:

```text
 Number of things being brought:
 - Apples 7
 - Cups 3
 - Cakes 0
 - Ham Sandwiches 3
 - Apple Pies 1
```
