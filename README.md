# 15 Python Mini Projects 🛠️

Projects built alongside my [30-day Python plan](https://github.com/chauhanchanchal/python-practice).

## Project list

| Done | No. | Project | Build on | Concepts |
|---|---|---|---|---|
| ⬜ | 1 | Bill splitter | Day 2 | input, float, operators, f-strings |
| ⬜ | 2 | Grade calculator | Day 3 | conditions, comparison operators |
| ⬜ | 3 | Number guessing game | Day 5 | while, break, random |
| ⬜ | 4 | Times table quiz | Day 6 | loops, random, counters |
| ⬜ | 5 | Password strength checker | Day 8 | strings, conditions |
| ⬜ | 6 | To-do list | Day 10 | lists, loops, methods |
| ⬜ | 7 | Contact book | Day 12 | dictionaries, sorting |
| ⬜ | 8 | Unit converter | Day 14 | functions, default arguments |
| ⬜ | 9 | Expense tracker | Day 17 | files, csv, dictionaries |
| ⬜ | 10 | ATM simulator | Day 18 | exceptions, loops, functions |
| ⬜ | 11 | Password generator | Day 19 | modules, strings |
| ⬜ | 12 | Library management system | Day 21 | OOP, inheritance, files |
| ⬜ | 13 | Weather app | Day 28 | requests, JSON, exceptions |
| ⬜ | 14 | Student database | Day 29 | sqlite3, type hints, pytest |
| ⬜ | 15 | Marks analyser | Day 30 | pandas, NumPy, matplotlib |

Change ⬜ to ✅ when a project is uploaded.

## 1. Bill splitter

Split a restaurant bill with a tip. **Build on day 2.**

**Features**
- Ask bill, tip % and people
- Show tip, total and share per person
- Two decimal places

**Concepts:** input, float, operators, f-strings  
**Folder:** `01-bill-splitter/` with `main.py` and `README.md`  
**Commit message:** `feat: add bill splitter`

## 2. Grade calculator

Turn subject marks into a result. **Build on day 3.**

**Features**
- Marks for 5 subjects
- Total, percentage and grade
- Reject marks outside 0-100

**Concepts:** conditions, comparison operators  
**Folder:** `02-grade-calculator/` with `main.py` and `README.md`  
**Commit message:** `feat: add grade calculator`

## 3. Number guessing game

Guess a secret number. **Build on day 5.**

**Features**
- Random number 1-100
- Too high / too low hints
- Count attempts and offer replay

**Concepts:** while, break, random  
**Folder:** `03-number-guessing-game/` with `main.py` and `README.md`  
**Commit message:** `feat: add number guessing game`

## 4. Times table quiz

Practise multiplication against the computer. **Build on day 6.**

**Features**
- 10 random questions
- Score at the end
- Show the correct answer after a mistake

**Concepts:** loops, random, counters  
**Folder:** `04-times-table-quiz/` with `main.py` and `README.md`  
**Commit message:** `feat: add times table quiz`

## 5. Password strength checker

Rate a password as weak, medium or strong. **Build on day 8.**

**Features**
- Check length, cases, digits, symbols
- List what is missing
- Never save the password

**Concepts:** strings, conditions  
**Folder:** `05-password-strength-checker/` with `main.py` and `README.md`  
**Commit message:** `feat: add password strength checker`

## 6. To-do list

Manage tasks in the terminal. **Build on day 10.**

**Features**
- Add, view, complete, delete
- Menu in a loop
- Show pending count

**Concepts:** lists, loops, methods  
**Folder:** `06-to-do-list/` with `main.py` and `README.md`  
**Commit message:** `feat: add to-do list`

## 7. Contact book

Store and search contacts. **Build on day 12.**

**Features**
- Add, search, update, delete
- No duplicate names
- List alphabetically

**Concepts:** dictionaries, sorting  
**Folder:** `07-contact-book/` with `main.py` and `README.md`  
**Commit message:** `feat: add contact book`

## 8. Unit converter

Convert length, weight and temperature. **Build on day 14.**

**Features**
- One function per conversion
- Menu to choose
- Handle unknown choices

**Concepts:** functions, default arguments  
**Folder:** `08-unit-converter/` with `main.py` and `README.md`  
**Commit message:** `feat: add unit converter`

## 9. Expense tracker

Record spending and see totals. **Build on day 17.**

**Features**
- Add expense with category
- Save to CSV
- Totals by category

**Concepts:** files, csv, dictionaries  
**Folder:** `09-expense-tracker/` with `main.py` and `README.md`  
**Commit message:** `feat: add expense tracker`

## 10. ATM simulator

A practice bank machine with pretend money. **Build on day 18.**

**Features**
- PIN with three attempts
- Deposit, withdraw, balance
- No crash on bad input

**Concepts:** exceptions, loops, functions  
**Folder:** `10-atm-simulator/` with `main.py` and `README.md`  
**Commit message:** `feat: add atm simulator`

## 11. Password generator

Create random passwords. **Build on day 19.**

**Features**
- Choose length
- Choose character types
- Use the secrets module

**Concepts:** modules, strings  
**Folder:** `11-password-generator/` with `main.py` and `README.md`  
**Commit message:** `feat: add password generator`

## 12. Library management system

Issue and return books. **Build on day 21.**

**Features**
- Book and Member classes
- Issue and return
- Save data to a file

**Concepts:** OOP, inheritance, files  
**Folder:** `12-library-management-system/` with `main.py` and `README.md`  
**Commit message:** `feat: add library management system`

## 13. Weather app

Show current weather for a city. **Build on day 28.**

**Features**
- City name to coordinates with Open-Meteo
- Temperature and wind
- Friendly message for errors

**Concepts:** requests, JSON, exceptions  
**Folder:** `13-weather-app/` with `main.py` and `README.md`  
**Commit message:** `feat: add weather app`

## 14. Student database

Keep student records in a database. **Build on day 29.**

**Features**
- Add, search, update, delete
- SQLite file
- Tests for the main functions

**Concepts:** sqlite3, type hints, pytest  
**Folder:** `14-student-database/` with `main.py` and `README.md`  
**Commit message:** `feat: add student database`

## 15. Marks analyser

Analyse a class result sheet. **Build on day 30.**

**Features**
- Load a CSV
- Average, topper, pass percentage
- Save one chart with matplotlib

**Concepts:** pandas, NumPy, matplotlib  
**Folder:** `15-marks-analyser/` with `main.py` and `README.md`  
**Commit message:** `feat: add marks analyser`

## How to build and upload each one

1. Create the project's folder inside `python-mini-projects`.
2. Write the steps as comments in `main.py`, then write the code under each comment.
3. Test it with normal input and with wrong input.
4. Copy the template below into that folder's `README.md`.
5. Double-click `sync.bat` and type the commit message.

## README template for each project

```markdown
# Project name

One line saying what it does.

## Features
- 
- 

## How to run
python main.py

## Sample output
Paste what you see in the terminal.

## What I learned
- 

## What I would add next
- 
```
