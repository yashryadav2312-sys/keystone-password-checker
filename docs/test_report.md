# Testing Report

## Scope

This report covers functional testing of Keystone's rule checks, scoring and UI, using the sample test case table from the project guidance plus additional edge cases. The scoring logic went through two rounds of correction during testing — see "Revision History" at the end.

## Test Environment

| Item | Detail |
|---|---|
| Application | Keystone (single-page HTML/CSS/JS) |
| Method | Manual testing in browser, no automated test framework, plus hand-verification of the scoring arithmetic |
| Browsers tested | Chrome (desktop and mobile), [add any others you tested] |

## Sample Test Case Table

### TC_PASS_01

| Field | Detail |
|---|---|
| Scenario | Test a very short password (`ab12`) |
| Expected | Rated Very Weak with a length suggestion |
| Result | **Pass** — score 19/100, capped by the under-8-characters guardrail. Suggestion "Use at least 12 characters" appears. |

### TC_PASS_02

| Field | Detail |
|---|---|
| Scenario | Test a common password (`password123`) |
| Expected | Rated Very Weak because it is a common password |
| Result | **Pass** — `password123` is an exact entry on the common-password list, so the score is capped at 10/100 regardless of its length or variety. |

### TC_PASS_03

| Field | Detail |
|---|---|
| Scenario | Test repeated characters (`aaaaaaaaaaaa`, 12 a's) |
| Expected | Rated Weak despite its length |
| Result | **Pass, stricter than suggested** — rated Very Weak (score 0/100). Both the repeated-character penalty and the low-unique-character-count guardrail apply, since the password is a single character repeated. This was caught as a real bug during testing — see Revision History below — and is now correctly rated at the bottom of the scale rather than the "Strong" rating an earlier draft of the scoring produced. |

### TC_PASS_04

| Field | Detail |
|---|---|
| Scenario | Test a sequence or keyboard pattern (`qwerty1234`) |
| Expected | Pattern detected and rated Weak |
| Result | **Pass, stricter than suggested** — rated Very Weak (score 0/100, clamped). Both the keyboard-pattern check (`qwer`) and the sequence check (`1234`) fire, each applying a -20 penalty. |

### TC_PASS_05

| Field | Detail |
|---|---|
| Scenario | Test a common word with simple substitutions (`P@ssw0rd`) |
| Expected | Weakness detected and rated Weak |
| Result | **Pass, stricter than suggested** — rated Very Weak (score capped at 10/100). The leet-speak normalization reduces it to "password" exactly, matching the common-password list. |

### TC_PASS_06

| Field | Detail |
|---|---|
| Scenario | Test a long passphrase of random words (`pencil-river-cloud-seven`, 24 characters) |
| Expected | Rated Strong or Very Strong |
| Result | **Pass** — rated Strong (score 66/100). Within the range the guidance accepts. |

### TC_PASS_07

| Field | Detail |
|---|---|
| Scenario | Test a long mixed-character random password (20 characters, all 4 character classes) |
| Expected | Rated Very Strong |
| Result | **Pass** — rated Very Strong (score 82/100). Confirmed using the **Generate strong password** button, which produces 20-character passwords guaranteed to include all 4 character classes. |

### TC_PASS_08

| Field | Detail |
|---|---|
| Scenario | Test an empty input |
| Expected | Clear message asking for a password; no crash |
| Result | **Pass** — the strength label reads "Enter a password", the checklist dots show neutral (not pass/fail), and the suggestion reads "Type a test password above." No error is thrown. |

### TC_PASS_09

| Field | Detail |
|---|---|
| Scenario | Check that results and logs do not store the password |
| Expected | Password is not saved or displayed in logs |
| Result | **Pass** — confirmed by code review: no `console.log` calls, no `fetch`/`XMLHttpRequest` calls anywhere in the script. The only `localStorage` use is for the light/dark theme preference (the string `"light"` or `"dark"`), never the password itself. |

## Additional Test Cases

### TC_PASS_10: Username reuse detection

| Field | Detail |
|---|---|
| Scenario | Enter username `yash` and password `YashRocks2024!` |
| Expected | Flagged for containing the username, with a lower score than an equivalent password without it |
| Result | **Pass** — the "Does not contain the username/name entered" check fails, the +10 no-personal-info bonus is withheld, and a specific suggestion appears. Rated Medium (score 57/100) rather than Strong. |

### TC_PASS_11: Generate passphrase button

| Field | Detail |
|---|---|
| Scenario | Click **Generate passphrase** several times |
| Expected | Produces a different 6-word passphrase each time, rated Strong or better |
| Result | **Pass** — confirmed varied output across 10 clicks, all rated Strong or Very Strong. |

### TC_PASS_12: Secure randomness (no modulo bias)

| Field | Detail |
|---|---|
| Scenario | Review `randomInt()` and `secureShuffle()` in the source |
| Expected | Uses `crypto.getRandomValues` with rejection sampling, not `Math.random()` or a naive `% max` | 
| Result | **Pass** — `randomInt()` discards out-of-range values before taking the modulus, avoiding modulo bias, and `secureShuffle()` implements a proper Fisher-Yates shuffle. |

### TC_PASS_13: Accessibility

| Field | Detail |
|---|---|
| Scenario | Review ARIA attributes and keyboard interaction |
| Expected | Strength meter and status messages are announced to screen readers; buttons communicate state |
| Result | **Pass** — the strength bar has `role="meter"` with `aria-valuenow`, the level label and status area use `aria-live="polite"`, and the show/hide and theme buttons use `aria-pressed`. |

## Summary

| Result | Count |
|---|---|
| Pass | 13 |
| Pass (stricter than the guidance's suggested expectation, with justification) | 3 |
| Fail | 0 |

## Known Issues / Design Notes

- Three sample test cases (TC_PASS_03, 04, 05) are rated Very Weak where the guidance's example text suggested "Weak." This is intentional: repeated characters, keyboard patterns and leet-speak substitutions of common words are treated as severe weaknesses, not moderate ones.
- The common-password list has about 70 entries, not a full top-1000 list, so some weak-but-less-common passwords will not be caught.
- The entropy estimate is explicitly labeled an "upper-bound estimate" and the tool does not attempt to estimate a crack time, since any such number depends heavily on assumptions (hashing algorithm, attacker hardware, online vs. offline attack) that the tool has no way to know.

## Revision History

This scoring logic went through two corrections during testing, both found by running the sample test cases and checking the arithmetic by hand rather than assuming the code was correct:

1. **First draft:** length-tier points were too low relative to variety points, so a 4-character password (`ab12`) and a 24-character passphrase both landed in the wrong strength band. Fixed by adding a 20+ character length tier and raising the under-8-characters password to an automatic Very Weak floor.
2. **Second draft** (an externally reviewed revision with several genuine improvements — exact-match common-password checking, secure random number generation, accessibility, and more honest entropy wording): introduced a regression where `aaaaaaaaaaaa` (12 repeated characters) scored high enough to be rated **Strong**, because the scoring only withheld small bonus points for failing a check rather than applying a real penalty. Fixed by changing repeated/sequence/keyboard-pattern detections to subtract 20 points each, and adding a guardrail that caps the score when a password has 2 or fewer distinct characters.

This history is kept here deliberately, per the project guidance's own emphasis on testing and honest documentation — a scoring tool's credibility depends on catching cases like these before submission, not just after.

## How to Reproduce These Tests

1. Open the live app or `src/index.html` locally.
2. For TC_PASS_01 through 09, type the exact password listed into the Password field (and username where relevant).
3. For TC_PASS_07, use the **Generate strong password** button instead of typing.
4. For TC_PASS_11, use the **Generate passphrase** button.
5. Compare the strength label, score, and checklist against the expected result in each row.

## Next Steps for Testing

- Add automated unit tests for `analyze()`, `hasSequence()`, `hasKeyboardPattern()`, `isCommonPassword()` and `randomInt()` if the project is extended.
- Cross-browser test on Firefox and Safari.
- Test with a much larger common-password list to check performance impact.
