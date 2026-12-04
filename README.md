
# PLP Python Week 6 Assignment
## Assignment: Safe Functions and Error Handling

### Project Description
This project demonstrates how to handle errors in Python using try and except. It contains three safe functions that prevent common errors from crashing a program.

### Files

- **safe_tools.py:** Contains three functions: safe_divide(), safe_number(), and get_field(). Each function handles a specific error using try and except.

- **README.md:** Provides information about the assignment, describes the project files, and explains the importance of error handling.

### Question: Why can the if check not catch "abc" on its own?

An if statement checks conditions, but it does not automatically handle errors that occur when converting text into an integer. When Python tries to convert "abc" using int(), it raises a ValueError because the text is not a valid whole number. Using try and except allows the program to catch this error and return a helpful message instead of crashing.

### Expected Output

5.0
Cannot divide by zero
42
Not a number
82
Field not found
