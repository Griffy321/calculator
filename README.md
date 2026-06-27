# Calculator

A small command-line calculator written in Python. You enter numbers and operators
(`+`, `-`, `*`, `/`) one at a time and it evaluates left-to-right as you go, keeping a
running value. Uses `decimal.Decimal` for precise arithmetic and logs each completed
operation to a history file.

## Usage

```bash
python main.py
```

Then type a number, an operator, another number, and so on. Type `clear` to reset the
running value, or stop the program to exit.

## Files

- `main.py` — interactive input loop and calculator state
- `operations.py` — arithmetic operations and input validation helpers
- `history.py` — logs completed operations
