# Scoring Rules

This document explains exactly how Keystone turns a password into a score and a strength level, so the logic in `src/index.html` can be checked or reused without reading the code.

> This scoring system went through two corrections during testing before reaching this version. See "Revision History" in `docs/test_report.md` for what changed and why — it's a useful record of how testing actually improved the tool, not just confirmed it worked.

## 1. Points Awarded

### Length

| Password length | Points |
|---|---|
| 0–7 characters | 0 |
| 8–11 characters | 15 |
| 12–15 characters | 25 |
| 16–19 characters | 35 |
| 20+ characters | 40 |

### Character variety

+8 points for each character class present, up to 4 classes (32 points max):

| Class | Example |
|---|---|
| Lowercase letter | a-z |
| Uppercase letter | A-Z |
| Digit | 0-9 |
| Symbol | anything else, e.g. `!@#$%^&*` |

### Username/name check

+10 points if the entered username or name does **not** appear inside the password (0 points if it does — see Step 6 below for why this is a bonus-withheld design rather than a penalty).

## 2. Points Subtracted

| Weakness detected | Penalty |
|---|---|
| Repeated character (same character 3+ times in a row, e.g. `aaa`) | -20 |
| Simple sequence (4+ consecutive letters or digits, forward or backward, e.g. `abcd`, `4321`) or a short block repeated (e.g. `abcabc`, `121212`) | -20 |
| Keyboard pattern (4+ consecutive keys from a keyboard row, e.g. `qwer`, `qazwsx`) | -20 |

These are real penalties subtracted from the running total, not just withheld bonuses — this matters. An earlier version of this scoring only withheld a small +5 bonus for each of these checks, which meant a password like `aaaaaaaaaaaa` could still score high purely from its length and the bonuses it didn't lose. Making these -20 penalties fixed that.

## 3. The Common-Password Override

Before anything else, the password is **normalized**:

1. Lowercased.
2. Common leet-speak substitutions reversed (`@`→a, `4`→a, `0`→o, `1`→l, `!`→i, `3`→e, `$`/`5`→s, `7`→t).
3. Everything that isn't a letter or digit is stripped out.

The normalized password is then compared against the built-in common-password list, using an **exact match only** (not a substring match — see Step 6 below). If it matches exactly:

> **The result is always forced to Very Weak (score capped at 10), regardless of length or character variety.**

This matches the guidance's explicit rule: a complex-looking password built from a common word (e.g. `P@ssw0rd123!`) is still fundamentally weak, because it's one of the first patterns an attacker's cracking tool will try. Using exact match rather than substring match avoids false positives — a long, genuinely strong password shouldn't be flagged just because a 5-letter common word happens to appear inside it somewhere.

## 4. Guardrails (Applied After Points Are Totaled)

| Condition | Effect |
|---|---|
| Password under 8 characters | Score capped at 19 |
| Password 8–11 characters | Score capped at 59 |
| 2 or fewer distinct characters used, and length ≥ 8 | Score capped at 15 |
| Exact match on the common-password list | Score capped at 10 |

The "2 or fewer distinct characters" guardrail exists specifically to catch passwords like `aaaaaaaaaaaa` or `ababababab` that are long but have almost no real information content — length alone doesn't make a password strong if it's built from only one or two repeating symbols.

## 5. Turning the Score into a Level

After all points, penalties and guardrails are applied, the score is clamped to 0–100, then mapped to a level:

| Score range | Level |
|---|---|
| 0–19 | Very Weak |
| 20–39 | Weak |
| 40–59 | Medium |
| 60–79 | Strong |
| 80–100 | Very Strong |

## 6. Entropy Estimate (Separate from the Score, Informational Only)

Entropy is calculated independently of the pass/fail score, purely as extra context:

1. **Character pool size** — the sum of the sizes of character classes actually used (26 lowercase + 26 uppercase + 10 digits + 32 symbols, only counting classes present).
2. **Upper-bound entropy (bits)** = password length × log₂(pool size).

This is deliberately labeled an "upper-bound estimate," not a crack-time prediction. An earlier version of this tool also estimated a crack time in seconds/years/centuries, assuming a fixed guessing speed — that number was removed, because it depends heavily on assumptions (hashing algorithm, attacker hardware, online vs. offline attack) the tool has no way to actually know, and presenting a specific time figure risked implying a precision and guarantee the tool cannot honestly offer.

## 7. Why These Specific Design Choices

- **Real penalties, not withheld bonuses, for pattern detection** — the earlier "withheld bonus" design let a password's length and variety outweigh a severe weakness like total repetition. Subtracting points directly ensures a single critical flaw can dominate the score the way it would for a real attacker.
- **Exact-match common-password check, not substring** — avoids penalizing a password just for coincidentally containing a short common word.
- **Common-password check always wins, regardless of score** — per the guidance's explicit instruction.
- **No crack-time estimate** — per the guidance's own tip: "Say 'estimated strength' and avoid promising a password is 'unhackable.'" The same caution applies to precise-sounding time estimates.
- **Low-unique-character guardrail** — catches length-padding with trivial repetition, which the point system alone did not sufficiently penalize.
