# Python Math Quiz

A small command-line maths quiz, written as an exercise in clean Python coding practice for the course **Data Science Survival Skills** at Friedrich-Alexander-Universität Erlangen-Nürnberg.

The quiz itself is simple. The point of the exercise was the structure around it: small single-purpose functions, docstrings, input validation, packaging and unit tests.

## How it works

The quiz asks five questions. Each one combines a random number from 1 to 10 and a random number from 1 to 5 with `+`, `-` or `*`:

```
Welcome to the Math Quiz Game!

Question: 7 * 3
Your answer: 21
Correct! You earned a point.

Question: 8 - 4
Your answer: four
Invalid input! Please enter a valid integer.
Your answer: 4
Correct! You earned a point.
...
Game over! Your score is: 4/5
```

Invalid input such as text does not crash the program; the quiz simply asks again.

## Code structure

```
math_quiz/
├── __init__.py          package exports
├── __main__.py          enables python -m math_quiz
├── math_quiz.py         quiz logic
└── tests_math_quiz.py   unit tests
setup.py                 installable package with a command-line entry point
```

`math_quiz.py` is split into three small, testable functions plus the game loop:

| Function | Purpose |
|---|---|
| `integer_generator(min_num, max_num)` | random integer in a range |
| `operator_generator()` | random operator from `+`, `-`, `*` |
| `problem_generator(n1, n2, oper)` | question text and correct answer |
| `math_quiz()` | runs the game and keeps the score |

## How to run

No third-party packages are needed.

```bash
# Run directly
python -m math_quiz

# Or install it as a package and use the command
pip install .
math_quiz
```

Run the tests:

```bash
python -m unittest math_quiz.tests_math_quiz
```

## Tools

Python, unittest, setuptools
