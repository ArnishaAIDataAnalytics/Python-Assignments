# Python Assignments

A practical starting point for learning Python through hands-on assignments and small projects. This repository is intended for beginners and is not tied to a specific assignment or course.

## Prerequisites

Before getting started, you should have:

- A computer running Windows, macOS, or Linux
- Basic familiarity with files, folders, and a terminal or command prompt
- A text editor or IDE, such as [Visual Studio Code](https://code.visualstudio.com/)
- [Python 3](https://www.python.org/downloads/) installed
- Git if you plan to clone or contribute to the repository

Check your Python installation:

```bash
python --version
```

On some systems, the command is `python3` instead:

```bash
python3 --version
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/ArnishaAIDataAnalytics/Python-Assignments.git
cd Python-Assignments
```

If you already have the repository locally, open a terminal in the repository folder instead.

### 2. Create a virtual environment

A virtual environment keeps project dependencies separate from Python packages installed globally.

**Windows:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

When activated, your terminal prompt usually starts with `(.venv)`.

### 3. Install dependencies

If a future assignment includes a `requirements.txt` file, install it with:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

No dependencies are required for basic Python examples that use only the standard library.

## Learning Path

Work through these topics in order, practicing each one before moving to the next:

1. **Python basics:** comments, variables, data types, and operator precedence
2. **Input and output:** `input()`, `print()`, formatting, and string methods
3. **Control flow:** `if`, `else`, `elif`, `for`, `while`, `break`, and `continue`
4. **Data structures:** lists, tuples, dictionaries, and sets
5. **Functions:** parameters, return values, scope, and reusable code
6. **Modules and packages:** imports, standard-library modules, and project structure
7. **Files:** reading and writing text and CSV files
8. **Errors and debugging:** exceptions, `try`/`except`, traceback messages, and the debugger
9. **Object-oriented programming:** classes, objects, methods, inheritance, and composition
10. **Testing:** assertions, `unittest`, or `pytest`
11. **Small projects:** calculators, quizzes, file tools, data analysis, and APIs

For every assignment, try to understand the problem, outline a solution, write code, test edge cases, and improve the implementation.

## Running Python Examples

Run a Python file from the repository root:

```bash
python filename.py
```

If `python` is not available on your system, use `python3`:

```bash
python3 filename.py
```

To experiment interactively:

```bash
python
```

In the interactive prompt, enter `exit()` or press `Ctrl+D` (`Ctrl+Z` followed by Enter on Windows) to quit.

## Repository Use

Keep assignments organized and easy to identify:

```text
Python-Assignments/
|-- README.md
|-- assignments/
|   |-- 01-variables/
|   |   |-- README.md
|   |   `-- solution.py
|   `-- 02-control-flow/
|       |-- README.md
|       `-- solution.py
`-- projects/
    `-- example-project/
        `-- main.py
```

Suggested workflow:

1. Create or update an assignment folder.
2. Read the assignment instructions carefully.
3. Write a solution in a `.py` file.
4. Include clear variable names, comments, and a simple test or example.
5. Run the program and test normal, boundary, and invalid inputs.
6. Review the code for repeated logic and opportunities to simplify it.

Example output-based check:

```bash
python assignments/01-variables/solution.py
```

## Practice Resources

- [Python Official Tutorial](https://docs.python.org/3/tutorial/)
- [Python Standard Library](https://docs.python.org/3/library/)
- [Python Exercises](https://www.w3schools.com/python/python_exercises.asp)
- [Exercism Python Track](https://exercism.org/tracks/python)
- [W3Schools Python Tutorial](https://www.w3schools.com/python/)
- [Real Python](https://realpython.com/)
- [HackerRank Python](https://www.hackerrank.com/domains/python)
- [LeetCode](https://leetcode.com/)

Choose resources that encourage solving problems yourself. Read the documentation, sketch an approach, and debug errors before looking for an answer.

## Helpful Git Commands

```bash
git status
git switch -c your-feature-name
git add README.md
git diff -- README.md
git commit -m "Update README"
git push -u origin your-feature-name
```

Always review `git diff` before committing to make sure only the intended files changed.