# Password Generator

A command-line tool that generates strong random passwords. Choose the length and which character sets to include (uppercase, digits, symbols); lowercase letters are always included.

![Password Generator running in a terminal](docs/demo.png)

## Run it

```bash
python password_generator.py
```

Python 3.8+, no dependencies.

## How it works

- Characters come from Python's `secrets` module (a cryptographically secure source), not `random`.
- The password always contains at least one character from every selected set, and the rest is filled from the combined pool, then shuffled.
- Turning a set off never makes the password shorter than the length you asked for.

## Use it from code

```python
from password_generator import generate_password

generate_password(length=20, use_special=False)
```
