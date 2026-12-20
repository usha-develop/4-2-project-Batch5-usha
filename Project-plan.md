
Python Error Hints in the Native Language with a User Study

##1. Introduction

Python is widely used by students and beginners. While writing and executing Python programs, students often encounter different types of errors. Beginners may find it difficult to understand these errors and correct them. This project aims to help students understand and correct Python errors by providing simple hints in their preferred language, either Telugu or English.

##2. Problem Statement

Python displays error messages mainly in English. Beginners may find it difficult to understand the cause of an error and how to fix it. This project focuses on providing additional correction hints in the student's preferred language without changing the original Python error message or source code.

##3. Proposed Solution

We propose a command-line-based Python error assistance tool. Students can write Python programs using any code editor, such as IDLE, VS Code or PyCharm. They can execute their saved Python files using our custom command, "pyhint", which uses the installed Python interpreter. When an error occurs, the tool captures the error details and provides a suitable correction hint in Telugu or English.

##4. Project Workflow

1. The student writes a Python program in their preferred code editor.
2. Saves the program with a ".py" extension.
3. Executes it using the command "pyhint program.py".
4. The tool runs the program using the installed Python interpreter.
5. If an error occurs, the tool captures the error type, message and available line number.
6. The captured information is sent to the Flask backend through an API.
7. The backend analyses the error and checks the MySQL database.
8. The system provides a correction hint in the selected language.
9. The student corrects the program and executes it again.
10. If the program executes successfully, its normal output is displayed.

##5. Main Modules

- Command-Line Execution Module: Accepts and executes Python files.
- Error Detection Module: Captures Python error messages, types and line information.
- Error Analysis Module: Analyses the error and identifies the possible mistake.
- Database Module: Stores common Python errors, their causes and correction hints in Telugu and English.
- Backend Module: Processes error information using Flask.
- Language Selection Module: Allows students to choose Telugu or English.

##6. Types of Errors Covered

- SyntaxError
- IndentationError
- NameError
- TypeError
- ValueError
- IndexError
- KeyError
- ZeroDivisionError
- AttributeError
- ModuleNotFoundError

##7. Tools and Technologies

- Programming Language: Python
- Backend: Flask
- Frontend: HTML, CSS and JavaScript
- Database: MySQL
- Error Capturing: Subprocess and Traceback
- Error Analysis: Regular Expressions and Python AST
- Database Connectivity: MySQL Connector for Python
- API Testing: Postman
- Version Control: Git and GitHub

##8. Implementation Plan

1. Study common Python errors and their causes.
2. Prepare correction hints in Telugu and English.
3. Design a MySQL database to store error information and correction hints.
4. Develop the command-line tool to execute Python files.
5. Implement error capturing and identification.
6. Develop the Flask backend and API.
7. Connect Flask with the MySQL database.
8. Implement language selection and correction hints.
9. Test the system with different Python programs and errors.

9. Testing and User Study

The system will be tested with different Python programs containing common errors. A user study will be conducted with beginner Python students to compare their experience with normal Python error messages and the proposed correction-hint system. The study will evaluate error understanding, correction time, successful corrections and student feedback.

##10. Expected Outcome

The expected outcome is a Python error assistance tool that captures programming errors during command-line execution and provides useful correction hints in Telugu or English. It will help beginners understand their mistakes and improve their Python programming skills.

##11. Conclusion

This project aims to make Python error correction easier for beginners through a command-line-based tool that provides simple correction hints in the student's preferred language.
