# Scoring Rules

This document explains exactly how Keystone turns a password into a score and a strength level, so the logic in `src/index.html` can be checked or reused without reading the code.

## 1. Points Awarded

### Length

| Password length | Points |
|---|---|
| 0 characters (empty) | 0 |
| 1–7 characters | 0 |
| 8–11 characters | 10 |
| 12–15 characters | 20 |
| 16+ characters | 30 |

### Character variety

+10 points for each character class present, up to 4 classes (40 points max):

| Class | Example |
|---|---|
| Lowercase letter | a-z |
| Uppercase letter | A-Z |
| Digit | 0-9 |
| Symbol | anything else, e.g. `!@#$%^&*` |

## 2. Points Subtracted

| Weakness detected | Penalty |
|---|---|
| Repeated character (same character 3+ times in a row, e.g. `aaa`) | -15 |
| Simple sequence (4+ consecutive letters or digits, forward or backward, e.g. `abcd`, `4321`) | -15 |
| Keyboard pattern (4+ consecutive keys from a keyboard row, e.g. `qwer`, `qazwsx`) | -15 |
| Username/name reused inside the password | -20 |

## 3. The Common-Password Override

Before anything else, the password is **normalized**:

1. Lowercased.
2. Common leet-speak substitutions reversed (`@`→a, `4`→a, `0`→o, `1`→l, `!`→i, `3`→e, `$`/`5`→s, `7`→t).
3. Everything that isn't a letter or digit is stripped out.

The normalized password is then compared against `data/common_passwords.txt`. If it matches, or clearly contains, a listed common password:

> **The result is always forced to Very Weak, regardless of its length or character variety.**

This matches the guidance's explicit rule: a complex-looking password built from a common word (e.g. `P@ssw0rd123!`) is still fundamentally weak, because it's one of the first patterns an attacker's cracking tool will try.

## 4. Turning the Score into a Level

After points are added and subtracted, the score is clamped to the range 0–100, then mapped to a level:

| Score range | Level |
|---|---|
| 0–19 | Very Weak |
| 20–39 | Weak |
| 40–59 | Medium |
| 60–79 | Strong |
| 80–100 | Very Strong |

If the common-password override applies, the level is **Very Weak** no matter what the numeric score would otherwise have been.

## 5. Entropy Estimate (Separate from the Score)

Entropy is calculated independently of the pass/fail score, purely as extra information:

1. **Charset size** — the sum of the sizes of character classes actually used (26 lowercase + 26 uppercase + 10 digits + 32 symbols, only counting classes present).
2. **Entropy (bits)** = password length × log₂(charset size).
3. **Rough crack time** assumes an attacker already has the password's hash and can test 10 billion guesses per second offline (a deliberately fast, conservative assumption) and needs on average half the full keyspace: seconds ≈ 2^bits ÷ 10,000,000,000 ÷ 2.

This number is always labeled "estimated" in the interface and is never used to override the rule-based score or the common-password rule — a high-entropy password that happens to be a known leaked password is still Very Weak.

## 6. Why These Specific Rules

- **Length weighted more than raw variety** — length contributes more to real cracking resistance than forcing extra symbol types, which research (and the guidance's own tip under "Very strict rules annoying users") shows often leads to predictable substitutions instead of genuinely stronger passwords.
- **Common-password check always wins** — per the guidance's explicit instruction in Step 6.
- **Substitutions normalized before common-password comparison** — directly addresses the guidance's "Substitution tricks missed" tip.
