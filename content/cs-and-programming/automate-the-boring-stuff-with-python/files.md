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
>>> Path('spam', 'bacon', 'eggs')
WindowsPath('spam/bacon/eggs')
>>> str(Path('spam', 'bacon', 'eggs'))
'spam\\bacon\\eggs'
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

## Reading and Writing Plaintext Files

## Copying and Moving Files and Folders

## Deleting Files

## Walking a Directory Tree
