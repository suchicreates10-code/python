# python
Python learning from 0 to more



# 🐍 Python Lesson 1: String Concatenation and Syntax

## 📚 Concept: String Manipulation

String manipulation is the process of modifying or combining strings of text (sequences of characters) in your Python program.

## ➕ Concatenation Using the `+` Operator

The most common way to **concatenate** (join together) two or more strings in Python is by using the **addition operator `+`**.

### 1. Joining Strings Directly

When you use the `+` symbol, the strings are immediately connected without any space.
```python
# Code
print("Data" + "Science")
```

**Output:**
```
DataScience
```

### 2. Adding Space or Separation

To include a space between the joined strings, you must explicitly include a space string `" "` using an additional `+` operator.
```python
# Code
print("Welcome" + " " + "Alex")
```

**Output:**
```
Welcome Alex
```

### 3. Adding Newlines

New lines can be created within a print function using the special escape sequence `\n` (backslash and n).
```python
# Code
print("First Line" + "\n" + "Second Line")
```

**Output:**
```
First Line
Second Line
```

## ⚠️ Critical Python Syntax: Indentation

Python is very strict about where code starts on a line.

**The Rule:** You must start writing your code (like the `print` function) at the beginning of the line.

**The Error:** If you put a space or a tab before the start of a function, it will result in an "indentation error".

---

### 📝 Key Takeaways

- Use `+` to concatenate strings
- Add `" "` explicitly for spaces
- Use `\n` for new lines
- Always start code at the beginning of the line (no leading spaces)
