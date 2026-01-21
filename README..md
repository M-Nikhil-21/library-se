# Library Book Management System

Course: CS2042 – Software Engineering  
Assignment: Agile Development with Git and Unit Testing  

## Description
This project implements a Library Book Management System using Python.
The system allows adding books, borrowing and returning books, and
generating a library status report. Development follows a three-sprint
Agile process with Git and unit testing.

## Technologies Used
- Python
- unittest
- Git

## Project Structure
library-se/
├── src/
│   └── library.py
├── tests/
│   └── test_library.py
├── docs/
│   ├── USER_STORIES.md
│   └── TRACEABILITY.md
├── README.md
└── .gitignore

## Run Tests
python -m unittest discover -s tests -p "test_*.py" -v

