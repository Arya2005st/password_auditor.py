 Password Auditor

A small Python tool that audits password strength. I built it while learning Python to practice classes, functional tools (`map`, `filter`, `lambda`), data structures, standard-library modules and a simple web API call.

> **Educational use only.** Use it to check your own passwords. The brute-force part is a tiny demo on a small alphabet, not a cracking tool.

 Features

- **Scoring** (`score`): 1 point each for length (8+ characters), an uppercase letter, a digit, and a symbol (`@ # ! *`). Maximum score is 4.
- **Score all passwords** (`score_all`): scores every password in the list using `map`.
- **Weak password filter** (`weak_password`): returns passwords scoring below 3 using `filter` and `lambda`.
- **Sorted score dictionary** (`score_dict`): maps each password to its score, sorted by score.
- **Common password check** (`common_check`): checks each password against a `set` of well-known passwords.
- **Brute-force simulator** (`brute_force`): uses `itertools.product` to try every combination of a small alphabet (`abcd`), counts the attempts and measures the time with `datetime`.
- **Leak check** (`powned_check`): uses the [Have I Been Pwned](https://haveibeenpwned.com/API/v3#PwnedPasswords) range API to see how many times a password appeared in known data breaches.
- **Report** (`report`): prints the run date and time, then for each password: score, weak/strong, common or not, and number of leaks.

How the leak check protects you

The password is never sent over the network. It is hashed with SHA-1 (`hashlib`) and only the **first 5 characters of the hash** are sent to the API (the k-anonymity model). The comparison with the rest of the hash happens locally.

 Requirements

- Python 3
- `requests`

```bash
pip install requests
```

 Usage

```python
pa = PasswordAuditor(['example1', 'Str0ng!Pass'])

print(pa.score_all())          # scores for every password
print(pa.weak_password())      # passwords with a score below 3
print(pa.score_dict())         # {password: score}, sorted by score
print(pa.common_check())       # {password: True/False}
print(pa.brute_force('ba'))    # ('ba', 9) -> found after 9 attempts
print(pa.powned_check('password'))  # number of times seen in breaches
pa.report()                    # full report with date and time
```
 What I practiced

- Classes and methods
- `map`, `filter`, `lambda`, `any`
- Dictionaries, sets and `sorted` with a `key`
- `itertools.product`
- `datetime` (timing and `strftime`)
- `hashlib` and `requests`

Possible improvements

- Read passwords from user input
- Save the report to a file
- Make the brute-force alphabet and length configurable
