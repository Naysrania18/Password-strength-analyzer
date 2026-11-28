# Password-strength-analyzer

Two small Python scripts: one rates how strong a password is, the other checks whether it has appeared in a known data breach using the [Have I Been Pwned](https://haveibeenpwned.com/API/v3#PwnedPasswords) range API.

## Strength check (`Code example`)

Scores a password out of six criteria:

- at least 8 characters
- a digit
- a lowercase letter
- an uppercase letter
- a special character
- not on a short list of common passwords

Score 6 is Very Strong, 5 Strong, 4 Medium, 3 Weak, below 3 Very Weak.

## Breach check (`API`)

Hashes the password with SHA-1 and sends only the first 5 characters of the hash to the API (k-anonymity). The rest of the hash is compared locally against the returned list, so the full hash never leaves your machine. It prints how many breaches contain the password.

## Getting started

Requires Python 3 and, for the breach check, `pip install requests`.

```
python "Code example"
python API
```

Both files end with an example password you can change. `Example of work` shows sample output.

## Limits

The common-password list has only five entries, and length is checked only against a minimum of 8. Treat the score as a teaching aid, not a security guarantee.

## License

No license file yet. Author: [Sandeep Kumar Naysrania](https://github.com/Naysrania18)
