---
draft: false
date: "2026-12-26T11:25:54+05:00"
title: "Section 11: Files"
linkTitle: "Files"
menuPre: ""
LastModifierDisplayName: AbuTurab
LastModifierEmail: thesajid@proton.me
collapsibleMenu: true
alwaysOpen: false
weight: 10
---

Variables are a fine way to store data while your program is running, but if you want your data to persist even after your program has finished, you need to save it to a file. You can think of a file's contents as a single string value, potentially gigabytes in size.

## Filenames and Absolute/Relative File Paths

A file has two key properties: a filename (usually written as one word) and a path. The path specifies the location of a file on the computer.

The part of the filename after the last period is called the **file's extension** and tells you a file's type.

![A file in a hierarchy of folders](/notes/automate-the-boring-stuff-with-python/files-1.webp)

The `C:\` part of the path is the root folder, which contains all the other folders. On Windows, the root folder is named `C:\` and is also called the **C:** drive. On macOS and Linux, the root folder is `/`.

### Standardizing Path Separators

On Windows, paths are written using _backslashes_ (\\) as the separator between folder names. The macOS and Linux operating systems, however, use the _forward slash_ (/) as their path separator.

The `Path()` function in the `pathlib` module handles all operating systems, so the best practice is to use forward slashes in your Python code. If you pass it the string values of individual file and folder names in your. `Path()` will return a string with a filepath using the correct path separators:

```python
>>> from pathlib import Path
>>> Path('spam', 'beef', 'eggs')
WindowsPath('spam/beef/eggs')
>>> str(Path('spam', 'beef', 'eggs'))
'spam\\beef\\eggs'
```

While the `WindowsPath` object may use `/` forward slashes, converting it to a string with the `str()` function requires using `\` backslashes. Notes that the convention for importing `pathlib` is to run from `pathlib` import `Path`, since otherwise you would have to enter `pathlib.Path` everywhere `Path` shows up in your code.

If you work with `Path` objects, `WindowsPath` and `PosixPath` never have to appear in your source code directly:

```python
>>> from pathlib import Path
>>> my_files = ['accounts.txt', 'details.csv', 'invite.docx']
>>> for filename in my_files:
...     print(Path(r'C:\Users\Al', filename))
...
C:\Users\Al\accounts.txt
C:\Users\Al\details.csv
C:\Users\Al\invite.docx
```

On Windows, the backslash separates directories, so you can’t use it in filenames. However, you can use backslashes in filenames on macOS and Linux. So, while Path(r"spam\eggs") refers to two separate folders (or a file eggs in a folder spam) on Windows, the same command would refer to a single folder (or file) named spam\eggs on macOS and Linux. For this reason, it’s usually a good idea to always use forward slashes in your Python code (and I’ll be doing so for the rest of this chapter). The `pathlib` module will ensure that your code always works on all operating systems.

### Joining Paths

We normally use the `+` operator to add two integer or floating-point numbers, such as in the expression `2 + 2`, which evaluates to the integer value 4. But we can also use the `+` operator to concatenate two string values, like the expression `"Hello" + "World"`. Similarly, the `/` operator that we normally use for division can combine `Path` objects and strings. This is helpful for modifying a `Path` object after you've already created it the `Path()` function.

```python
>>> from pathlib import Path
>>> Path('spam') / 'beef' / 'eggs'
WindowsPath('spam/beef/eggs')
>>> Path('spam') / Path('beef/eggs')
WindowsPath('spam/beef/eggs')
>>> Path('spam') / Path('beef', 'eggs')
WindowsPath('spam/beef/eggs')
```

The only thing you need to keep in mind when using the `/` operator for joining paths is that one of the first two values in the expression must be a `Path` object. This is because these expressions evaluate from left to right, and the `/` operator can be used on two `Path` objects or on a `Path` object and a string, but not on two strings:

```python
>>> 'spam' / 'beef'
Traceback (most recent call last):
  File "<python-input-0>", line 1, in <module>
TypeError: unsupported operand type(s) for /: 'str' and 'str'
```

So, either the first or second leftmost value must be a `Path` object for the entire expression to evaluate to a `Path` object.

The `/` operator replaces the older `os.path.join()` function.

![How `/` operator and a `Path` object evaluate](/notes/automate-the-boring-stuff-with-python/files-2.webp)

### More `pathlib` Module Functions

First import the module:

```python
>>> from pathlib import Path
```

#### Access the Home Directory

```python
>>> Path.home()
```

#### Specifying Absolute Vs. Relative Path

- An absolute path, which always begins with the root folder (`C:\` on Windows, and `/` on macOS and Linux)
- A relative path, which is relative to the program's current working directory.

![The relative paths for folders and files in teh working directory](/notes/automate-the-boring-stuff-with-python/files-3.webp)

The `./` at the start of a relative path is optional.

#### Creating New Folders

```python
>>> os.makedirs('C:\\delicious\\walnut\\waffles')
```

To make a directory from a `Path` object, call the `mkdir()` method:

```python
>>> Path(r'C:\Users\Al\spam').mkdir()
```

The `mkdir()` can only make one directory at a time unless you pass `parents=True`, in which case it creates all the necessary parent folders as well.

#### Handling Absolute and Relative Paths

Calling the `is_absolute()` method on a `Path` object will return `True` if it represents an absolute path or `False` if it represents a relative path:

```python
>>> Path.cwd()
WindowsPath('C:/Users/Al/AppData/Local/Programs/Python/Python312')
>>> Path.cwd().is_absolute()
True
>>> Path('spam/beef/eggs').is_absolute()
False
```

To get an absolute path, you can put `Path.cwd() /` in front the relative `Path` object. It will join the current working directory path with the provided relative path, and will return an absolute path:

```python
>>> Path('my/relative/path')
WindowsPath('my/relative/path')
>>> Path.cwd() / Path('my/relative/path')
WindowsPath('C:/Users/Al/Desktop/my/relative/path')
>>> Path('my/relative/path').absolute()
WindowsPath('C:/Users/Al/Desktop/my/relative/path')
```

If your relative path is relative to another path besides the CWD, replace `Path.cwd()` with that other path.

```python
>>> Path('my/relative/path')
WindowsPath('my/relative/path')
>>> Path.home() / Path('my/relative/path')
WindowsPath('C:/Users/Al/my/relative/path')
```

The above example gets an absolute path using the home directory instead of the CWD.

#### Getting the Parts of a Filepath

Given a `Path` object, you can extract the filepath's different parts as strings using several `Path` object attributes. These can be useful for constructing new filepaths based on existing ones.

![The parts of a Windows (top) and macOS/Linux (bottom) filepath Description](/notes/automate-the-boring-stuff-with-python/files-4.webp)

Note that Windows Path objects have a _drive_ attribute attribute, but macOS and Linux Path objects don't. The drive attribute doesn't include the first backslash.

```python
>>> p = Path('C:/Users/Al/spam.txt')
>>> p.anchor
'C:\\'
>>> p.parent
WindowsPath('C:/Users/Al')
>>> p.name
'spam.txt'
>>> p.stem
'spam'
>>> p.suffix
'.txt'
>>> p.drive
'C:'
```

#### Finding File Sizes and Timestamps

The `stat()` method returns a `stat_result` object with file size and timestamp information about a file.

```python
>>> calc_file = Path('C:/Windows/System32/calc.exe')
>>> calc_file.stat()
os.stat_result(st_mode=33279, st_ino=562949956525418, st_dev=3739257218,
st_nlink=2, st_uid=0, st_gid=0, st_size=27648, st_atime=1678984560,
st_mtime=1575709787, st_ctime=1575709787)
>>> calc_file.stat().st_size
27648
>>> calc_file.stat().st_mtime
1712627129.0906117
>>> import time
>>> time.asctime(time.localtime(calc_file.stat().st_mtime))
'Mon Apr  8 20:45:29 2024'
```

The `st_size` attribute of the `stat_result` object returned by the `stat()` method is the size of the file in bytes.

#### Finding Files Using Glob Patterns

The `*` and `?` characters can be used to match folder names and filenames in what are called **Glob Patterns**. Glob patterns are like a simplified regex language: the `*` character matches any text, and the `?` character matches exactly one character:

```text
'*.txt' matches all files that end with .txt.

'project?.txt' matches 'project1.txt', 'project2.txt', or 'projectX.txt'.

'*project?.*' matches 'catproject5.txt' or 'secret_project7.docx'.

'*' matches all filenames.
```

Path objects of folders have a `glob()` method for listig any content in the folder that matches the glob pattern.

```python
>>> p = Path('C:/Users/Al/Desktop')
>>> p.glob('*')
<generator object Path.glob at 0x000002A6E389DED0>
>>> list(p.glob('*'))
[WindowsPath('C:/Users/Al/Desktop/1.png'), WindowsPath('C:/Users/Al/
Desktop/22-ap.pdf'), WindowsPath('C:/Users/Al/Desktop/cat.jpg'),
WindowsPath('C:/Users/Al/Desktop/zzz.txt')]
```

You can also use the generator object that `glob()` returns in a `for` loop:

```python
>>> for name in Path('C:/Users/Al/Desktop').glob('*'):
>>>     print(name)
C:\Users\Al\Desktop\1.png
C:\Users\Al\Desktop\22-ap.pdf
C:\Users\Al\Desktop\cat.jpg
C:\Users\Al\Desktop\zzz.txt
```

If you want to perform an operation on every file in a folder, such as copying it to a backup folder or renaming it, the `glob('*')` method call can get you the list of `Path` objects for these files and folders.

#### Checking Path Validity

Many Python functions will crash if you supply them with nonexistent paths. `Path` objects have methods to check whether a given path exists and whether it is a file or folder:

- Calling `p.exists()` returns **True** if the path exists, and returns **False** if it doesn't exist.
- Calling `p.is.file()` returns **True** if the path exists and is a file, and returns **False** otherwise.
- Calling `p.is_dir()` returns **True** if the path exists and is a directory, and returns **False** otherwise.

## Reading and Writing Plaintext Files

**Plaintext files** contain only basic text characters, and don't include font, size, or color information. Text files with the `.txt` extension or Python script files with the `.py` extension are examples of plaintext files.

**Binary files** are all other filetypes, such as word processing documents, PDFs, images, spreadsheets, and executable programs. If you open a binary file in Notepad or TextEdit, it will look scrambled nonsense.

The `pathlib` module's `read_text()` method returns the full contents of a text file as a string. Its `write_text()` method creates a new text file (or overwrites an existing one) with the string passed to it:

```python
>>> from pathlib import Path
>>> p = Path('spam.txt')
>>> p.write_text('Hello, world!')
13
>>> p.read_text()
'Hello, world!'
```

The **13** that `write_text()` returns indicates that 13 characters were written to the file.

Keep in mind that these Path object methods allow only basic interactions with files. The more common way of writing to a file involves using the `open()` function and file objects. There are three steps to reading or writing file in Python:

1. Call the `open()` function to return a File object
2. Call the `read()` or `write()` method on the File object
3. Close the file by calling the close method on the File object.

### Using `open()` Function

#### Opening Files

```python
>>> from pathlib import Path
>>> hello_file = open(Path.home() / 'hello.txt', encoding='UTF-8')
```

The `open()` function will open the file in "reading plaintext" mode, or read mode for short. When file is opened in read mode, Python lets you read the file's data but not write or modify it in any way. Read mode is the default for files you open in Python.

Python's default, you can explicitly specify the mode by passing the string value `r`, as a second argument to `open()`.

The encoding named parameter specifies what encoding to use when converting the bytes in the file to a Python text string. The correct encoding is almost always "UTF-8" which is also the default encoding used on macOS and Linux. Windows uses "cp1252" for its default encoding (also known as extended ASCII).

#### Reading the Content of Files

To read the content of files:

```python
>>> hello_content = hello_file.read()
>>> hello_content
'Hello, world!'
```

Alternatively, you can use the `readlines()` method to get a list of string values from the file, one for each line of text.

#### Writing to Files

Python allows you to write content to a file, just as the `print()` function writes string to the screen.

Write mode will overwrite the existing file, which is similar to overwriting a variable's value with a new value. Pass "w" as the second argument to `open()` to open the file in write mode.

Append mode, on the other hand, will append text to the end of the existing file. Pass "a" as the second argument to `open()` to open the file in append mode.

If the filename passed to `open()` doesn't exist, both write and append mode will create a new, blank file.

```python
>>> brisket_file = open('brisket.txt', 'w', encoding='UTF-8')
>>> brisket_file.write('Hello, world!\n')
14
>>> brisket_file.close()
>>> brisket_file = open('brisket.txt', 'a', encoding='UTF-8')
>>> brisket_file.write('brisket is not a vegetable.')
25
>>> brisket_file.close()
>>> brisket_file = open('brisket.txt', encoding='UTF-8')
>>> content = brisket_file.read()
>>> brisket_file.close()
>>> print(content)
Hello, world!
Brisket is not a vegetable.
```

#### Using with Statements

Every file on which your program calls `open()` needs `close()` caled on it as well, but you may forget to include the `close()` function, or your program might skip over the `close()` call in certain circumstances.

Python's `with` statement makes it easier to automatically close files. A `with` statement creates something called a context manager that Python uses to manage resources.

The `with` statement adds a block code that begins by allocating the resource and then releases it when the program execution leaves the block, which could happen due to a `return` statement, an unhandled exception being raised, or some other reason.

```python
file_obj = open('data.txt', 'w', encoding='utf-8')
file_obj.write('Hello, world!')
file_obj.close()
file_obj = open('data.txt', encoding='utf-8')
content = file_obj.read()
file_obj.close()
```

Here is the equivalent code using `with` statement:

```python
with open('data.txt', 'w', encoding='UTF-8') as file_obj:
    file_obj.write('Hello, world!')
with open('data.txt', encoding='UTF-8') as file_obj:
    content = file_obj.read()
```

#### Saving Variables with the `shelve` Module

You can save variables in your Python programs to binary shelf files, using the `shelve` module. This lets your program restore that data to the variables the next time it is run.

You could use this technique to add Save and Open features to your program; e.g., if you ran a program and entered some configuration settings, you could save those settings to a shelf file. And then have the program load the settings the next time it is run.

```python
>>> import shelve
>>> shelf_file = shelve.open('mydata')

>>> shelf_file['cats'] = ['Zophie', 'Pooka', 'Simon']
>>> shelf_file.close()
```

You can make changes to the shelf value as if it were a dictionary.

Your programs can use the `shelve` module to later reopen and retrieve the data from these shelf files. Shelf values don't have to be opened in read or write mode; they allow both reading and writing once opened:

```python
>> shelf_file = shelve.open('mydata')
>>> type(shelf_file)
<class 'shelve.DbfilenameShelf'>
>>> shelf_file['cats']
['Zophie', 'Pooka', 'Simon']
>>> shelf_file.close()
```

Just like dictionaries, shelf values have `keys()` and `values()` methods that will return list-like values of the keys and values in the shelf. Becuase these return values are not true lists, you should pass them to the `list()` function to get them in list form:

```python
>>> shelf_file = shelve.open('mydata')
>>> list(shelf_file.keys())
['cats']
>>> list(shelf_file.values())
[['Zophie', 'Pooka', 'Simon']]
>>> shelf_file.close()
```

## Copying and Moving Files and Folders

## Deleting Files

## Walking a Directory Tree
