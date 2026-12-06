# Calc

A web-based calculator built with Flask that allows users to perform arithmetic calculations, maintain a personal calculation history, and edit previously stored expressions.

## Features

- Keyboard and on-screen calculator input
- Persistent, timestamped calculation history
- Custom names for saved calculations
- Editing previously saved calculations for recalculation
- User registration and authentication

## Installation

Install the required dependencies:
```bash
python3 -m pip install -r requirements.txt
```

## Running the Application

Start the Flask application:

```bash
python3 app.py
```

Open http://127.0.0.1:5000 in your browser.

The database and secret key are automatically generated on first launch.

## Technologies

|Technology|Purpose                   |
|----------|--------------------------|
|Python    |Backend logic             | 
|Flask     |Web application framework | 
|SQLite    |Database management       | 
|Jinja2    |HTML templating           | 
|JavaScript|Interactive interface     |
|HTML/CSS  |Page structure and styling| 
|Bootstrap |Frontend framework        |

## Supported Operations

|Operator |Operation|
|---------|---------------|
|`+`       |Addition      | 
|`-`       |Subtraction   | 
|`*` or `x`|Multiplication| 
|`/` or `÷`    |Division  | 
|`()`        |Parentheses |

Decimal numbers, negative numbers and nested expressions are also supported.

## Calculation History

Calculations are stored in an SQLite database and associated with individual user accounts.

Each calculation contains:

|Field     |Description                   |
|----------|------------------------------|
|Name      |Optional user-defined name    |
|Time      |Original calculation timestamp|
|Expression|Mathematical expression       |
|Result    |Evaluated numerical result    |

## Expression Evaluation

Expressions are checked before calculation to ensure they are not empty, exceed the maximum length, or contain invalid characters.

Expressions are then parsed using Python's Abstract Syntax Tree (AST) module and evaluated recursively without using `eval()`.

## Background

The project was originally developed as my final project for Harvard's CS50x: Introduction to Computer Science.
