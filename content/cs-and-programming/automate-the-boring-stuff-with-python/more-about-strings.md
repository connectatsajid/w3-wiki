---
draft: false
date: "2026-12-23T12:49:56+05:00"
title: "Section 8: More About Strings"
linkTitle: "More About Strings"
menuPre: ""
LastModifierDisplayName: AbuTurab
LastModifierEmail: thesajid@proton.me
collapsibleMenu: true
alwaysOpen: false
weight: 8
---

## Working with Strings

Let's look at some of the ways Python lets you write, print, and access strings in your code.

### String Literals

While string values are stored in the program's memory, the string values that literally appear in our code are called **string literals**.

Writing string literals in Python code seems straightforward: they begin and end with a single quotation mark, with the text of the string value in between.

### Double Quotes

But what happens when you need to use a quotation mark inside the string value, you will then put your text inside double quotes:

```Python
print("Alice's Toy")
```

### Escape Sequences

An escape sequence lets you use characters that are otherwise impossible to put into a string literal.

An escape sequence consists of a backlash(\\) followed by the character you want to add to the string.

```Python
print('Alice\'s Toy') # Output: Alice's Toy
```

Python knows that since the single quote in `Alice\'s` has a backlash, it is not a single quote meant to end the string value.

#### Common Python Escape Sequences

| Escape Sequences | Prints As…           |
| ---------------- | -------------------- |
| \\'              | Single quote         |
| \\"              | Double quote         |
| \\t              | Tab                  |
| \\n              | Newline (line break) |
| \\\              | backlash             |

### Raw Strings

You can place an `r` before the beginning quotation mark of a string to make it a raw string literal.

> A raw string makes it easier to enter string values that have backslashes by ignoring all escape sequences.

```Python
>>> print(r'The file is in C:\Users\Alice\Desktop')
The file is in C:\Users\Alice\Desktop
```

Because this is a raw string, Pytho considers the backlashes to be part of the string and not the start of an escape sequence.

### Multiline Strings

While you can use the `\n` escape sequence to insert a newline into a string, it's often easier to use multiline strings. A multiline string in Python begins and ends with either three single or three double quotes. Any quotes, tabs, or newlines in between the "triple quotes" are considered part of the string.

```Python
print('''Dear Alice,

Can you feed Eve's cat this weekend?

Sincerely,
Bob''')
```

### Multiline Comments

While the hash character(#) marks the beginning of a comment for the rest of the line, a multiline string is often used for comments that span multiple lines:

```Python
"""This is a test Python program.
Written by Al Sweigart al@inventwithpython.com

This program was designed for Python 3, not Python 2.
"""

def say_hello():
    """This function prints hello.
    It does not return anything."""
    print('Hello!')
```

The multiline string in this example is perfectly valid Python code.

### Indexes and Slices

Strings use indexes and slices the same way lists do. You can think of the string `'Hello world!'` as a list and each character in the string as an item with a corresponding index and negative index:

```text
'   H  e   l   l   o  ,     w  o  r  l  d   !  '
    0  1   2   3   4  5  6  7  8  9 10  11 12
  -13 -12 -11 -10 -9 -8 -7 -6 -5 -4 -3 -2  -1
```

If you specify an index, you'll get the character at that position in the string. If you specify a range from one index to another, the starting index is included and the ending index is not:

```python
>>> greeting = 'Hello, world!'
>>> greeting[0]
'H'
>>> greeting [4]
'o'
>>> greeting[-1]
'!'
>>> greeting[0:5]
'Hello'
>>> greeting[:5]
'Hello'
>>> greeting[7:-1]
'world'
>>> greeting[7:]
'world!'
```

### The `in` and `not in` Operators

You can use `in` and `not in` operators with strings just as you can with list values. An expression with two strings joined using `in` or `not in` will evaluate to a Boolean True or False:

```python
>>> 'Hello' in 'Hello, World'
True
>>> 'Hello' in 'Hello'
True
>>> 'HELLO' in 'Hello, World'
False
>>> '' in 'spam'
True
>>> 'cats' not in 'cats and dogs'
False
```

### F-Strings

Putting strings inside other strings is a common operation in programming. So far, we have been using the `+` operator and string concatenation to do this:

```python
>>> name = 'Al'
>>> age = 4000
>>> 'Hello, my name is ' + name + '. I am ' + str(age) + ' years old.'
'Hello, my name is Al. I am 4000 years old.'
>>> 'In ten years I will be ' + str(age + 10)
'In ten years I will be 4010'
```

However, this requires a lot of tedious typing. A simpler approach is to use **f-strings**, which let you place variable names or entire expressions within a string.

```python
>>> name = 'Al'
>>> age = 4000
>>> f'My name is {name}. I am {age} years old.'
'My name is Al. I am 4000 years old.'
>>> f'In ten years I will be {age + 10}'
'In ten years I will be 4010'
```

Everything between the curly brackets ({}) is interpreted as if it were passed to `str()` and concatenated with the `+` operator in the middle of the string.

## Useful String Methods

(Courtesy of [W3Schools](https://www.w3schools.com/python/python_ref_string.asp))

![](/notes/automate-the-boring-stuff-with-python/more-about-strings-1.webp)

![](/notes/automate-the-boring-stuff-with-python/more-about-strings-2.webp)

> [!NOTE]
> All string methods returns new values. They don't change the original string.

## Copying and Pasting Strings

The `pyperclip` module has `copy()` and `paste()` functions that can send text to and receive text from your computer's clipboard.

To install:

```console
pip install pyperclip
```

```python
>>> import pyperclip
>>> pyperclip.copy('Hello, world!')
>>> pyperclip.paste()
'Hello, world!'
```
