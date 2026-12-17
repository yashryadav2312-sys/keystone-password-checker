# Keystone — Password Strength Checker

A browser-based password strength checker. Type a password and Keystone scores its length, character variety, and common weaknesses, then shows a strength level, specific suggestions, and an entropy estimate. Everything runs locally — nothing typed into it is ever sent or stored anywhere.

**Live demo:** https://claude.ai/artifact/BmmaZMZFLvzLzVySGJgxzp

**Author:** Yash, S.E. Electronics & Telecommunication, Shree L. R. Tiwari College of Engineering

> ⚠️ Do not type a real password into any tool you do not trust, including this one. Keystone is a learning project; review the source before using it with anything sensitive.

## 1. Purpose of the Project

- Build a tool that checks how strong a password is and helps users improve it.
- Learn what makes a password strong: length, character variety, and avoiding common weaknesses.
- Understand why no checker is perfect, and explain its limitations honestly.
- Practice real-world skills: input validation, rule-based logic, user feedback design, testing and documentation.

## 2. Project Overview

| Field | Value |
|---|---|
| Project name | Keystone — Password Strength Checker |
| Level | Intermediate |
| Type | Cybersecurity and software development project |
| Main topics | Password security, character sets, entropy, common password lists, pattern detection, input handling, UI feedback, testing |
| Approach | Define strength rules, build the checking logic, add a strength indicator and suggestions, test with sample passwords, document the limitations |

## 3. Key Features

- Checks password length
- Checks character variety (lowercase, uppercase, numbers, symbols)
- Detects common weaknesses: common passwords (with leet-speak normalization, e.g. `P@ssw0rd`), repeated characters, simple sequences (`abcd`, `1234`), and keyboard patterns (`qwerty`, `qazwsx`)
- Detects personal-style weaknesses: the entered username/name appearing inside the password
- Calculates a strength score and shows a level: Very Weak, Weak, Medium, Strong, Very Strong
- Strength indicator as a 5-segment colored bar
- Clear, specific suggestions to improve the password
- Show/hide toggle while typing
- Estimated entropy (bits), charset size, and a rough offline crack-time estimate
- A strong-password generator and a random passphrase generator, both using `crypto.getRandomValues` (not `Math.random`, which is not cryptographically secure)

Not implemented: a real breached-password check (e.g. Have I Been Pwned). Doing this safely requires either sending data off-device or a k-anonymity range query; to keep the "never send the password anywhere" guarantee absolute and simple to audit, this version skips it. See `docs/limitations.md`.

## 4. Tools and Technologies

- **Language:** JavaScript (vanilla, no frameworks)
- **Interface:** Simple web page (HTML, CSS, JavaScript) — chosen over command-line or Streamlit so it is instantly shareable as a live link
- **Pattern matching:** native regular expressions
- **Common password list:** a curated list of ~70 widely-known weak passwords (see `data/common_passwords.txt`) — illustrative, not a full top-1000 list
- **Version control:** Git and GitHub
- **Editor:** any text editor / VS Code

## 5. Project Structure

```
keystone-password-checker/
├── src/
│   └── index.html          - Full application (self-contained)
├── data/
│   └── common_passwords.txt - Reference list of common weak passwords
├── docs/
│   ├── scoring_rules.md     - How the score and levels are calculated
│   ├── test_report.md       - Sample password test results
│   └── limitations.md       - What the checker cannot do
└── README.md                - This file
```

## 6. Checker Workflow

```mermaid
flowchart TD
    A[User enters a password] --> B[Check length]
    B --> C[Check character variety]
    C --> D[Check common passwords, repeats, sequences, keyboard patterns, username reuse]
    D --> E[Calculate the score]
    E --> F[Show strength level and indicator]
    F --> G[Show suggestions]
    G --> H[Password is not stored or sent anywhere]
```

## How It Works (Summary)

1. **Plan:** interface = simple web page; rules = length, character types, common passwords, patterns; levels = 5-tier score.
2. **Rules:** regex-based checks for character classes; a normalized (leet-speak-reversed) comparison against the common password list; sliding-window checks for repeats, sequences and keyboard rows.
3. **Scoring:** points for length and variety, penalties for each weakness found; a common-password match is always forced to Very Weak, regardless of score.
4. **Feedback:** a 5-segment colored bar, a pass/fail checklist of every rule, and specific suggestions tied to whichever rules failed.
5. **Privacy:** no network requests, no console logging, no storage; a visible warning not to enter a real password.

## Running Locally

No build step or server required.

```bash
git clone https://github.com/yashryadav2312-sys/keystone-password-checker.git
cd keystone-password-checker
# open src/index.html directly in a browser
```

## 11. Expected Outcome

- A working tool that checks password length, character variety, and common weaknesses.
- A clear strength indicator with specific improvement suggestions.
- Test results for different sample passwords (see `docs/test_report.md`).
- A limitations document that honestly explains what the checker cannot do.
- A GitHub-ready project with a clear README and documentation.

## 12. Skills Learned

- Understanding what makes a password strong
- Writing rule-based checking logic and regular expressions
- Designing a scoring system and user feedback
- Testing with sample inputs
- Handling sensitive input safely (no storage, no network calls)
- Explaining the limits of a security tool
- Technical documentation

## References

- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- NIST SP 800-63B (Digital Identity Guidelines, password guidance)
