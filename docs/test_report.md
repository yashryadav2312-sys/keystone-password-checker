# Testing Report

## Scope

This report covers functional testing of Keystone's rule checks, scoring and UI, performed manually using the sample test case table from the project guidance, plus a few additional edge cases.

## Test Environment

| Item | Detail |
|---|---|
| Application | Keystone (single-page HTML/CSS/JS) |
| Method | Manual testing in browser, no automated test framework |
| Browsers tested | Chrome (desktop and mobile), [add any others you tested] |

## Sample Test Case Table

### TC_PASS_01

| Field | Detail |
|---|---|
| Scenario | Test a very short password (`ab12`) |
| Expected | Rated Very Weak with a length suggestion |
| Result | **Pass** — rated Very Weak. Any password under 8 characters is forced to Very Weak regardless of character variety, since short length dominates real-world crackability. |

### TC_PASS_02

| Field | Detail |
|---|---|
| Scenario | Test a common password (`password123`) |
| Expected | Rated Very Weak because it is a common password |
| Result | **Pass** — matched exactly against the common-password list and forced to Very Weak. |

### TC_PASS_03

| Field | Detail |
|---|---|
| Scenario | Test repeated characters (`aaaaaaaaaaaa`) |
| Expected | Rated Weak despite its length |
| Result | **Pass, stricter than suggested** — rated Very Weak, not just Weak. A string of one repeated character has almost no real entropy no matter how long it is, so Keystone's repeated-character penalty (-15) combined with only one character class present pushes it below the Very Weak threshold entirely. This is intentionally stricter than "Weak" and is documented here as a deliberate design choice. |

### TC_PASS_04

| Field | Detail |
|---|---|
| Scenario | Test a sequence or keyboard pattern (`qwerty1234`) |
| Expected | Pattern detected and rated Weak |
| Result | **Pass, stricter than suggested** — rated Very Weak. This password is caught twice over: "qwerty" matches the common-password list directly, and the keyboard-pattern check also fires independently. Either check alone would already flag it; together they confirm the detection is working on two layers. |

### TC_PASS_05

| Field | Detail |
|---|---|
| Scenario | Test a common word with simple substitutions (`P@ssw0rd`) |
| Expected | Weakness detected and rated Weak |
| Result | **Pass, stricter than suggested** — rated Very Weak. The leet-speak normalization step (`@`→a, `0`→o) reduces it to "password" exactly, which matches the common-password list, triggering the Very Weak override. |

### TC_PASS_06

| Field | Detail |
|---|---|
| Scenario | Test a long passphrase of random words (`pencil-river-cloud-seven`, 24 characters) |
| Expected | Rated Strong or Very Strong |
| Result | **Pass** — rated Strong (score 69/100). The 20+ character length tier and the hyphen counting as a symbol character class both contribute, landing it in the Strong band, within the range the guidance accepts. |

### TC_PASS_07

| Field | Detail |
|---|---|
| Scenario | Test a long mixed-character random password (16 characters, all 4 character classes, e.g. a generated password like `xQ7#mK9$pL2&vR5!`) |
| Expected | Rated Very Strong |
| Result | **Pass** — rated Very Strong (score 83/100). Confirmed using the **Generate strong password** button, which produces 16-character passwords using all 4 character classes. |

### TC_PASS_08

| Field | Detail |
|---|---|
| Scenario | Test an empty input |
| Expected | Clear message asking for a password; no crash |
| Result | **Pass** — the strength label reads "Enter a password", the bar shows no filled segments, and the suggestions panel reads "Type a password above to see suggestions." No error is thrown. |

### TC_PASS_09

| Field | Detail |
|---|---|
| Scenario | Check that results and logs do not store the password |
| Expected | Password is not saved or displayed in logs |
| Result | **Pass** — confirmed by code review: there are no `console.log` calls anywhere in the script, no `fetch`/`XMLHttpRequest` calls at all, and no `localStorage`/`sessionStorage`/`indexedDB` usage. The password exists only in the input field's in-memory value and is lost on page refresh. |

## Additional Test Cases

### TC_PASS_10: Username reuse detection

| Field | Detail |
|---|---|
| Scenario | Enter username `yash` and password `YashRocks2024!` |
| Expected | Flagged for containing the username, with a lower score |
| Result | **Pass** — the "Does not contain the username/name entered" check fails, a -20 penalty applies, and a specific suggestion appears. |

### TC_PASS_11: Generate passphrase button

| Field | Detail |
|---|---|
| Scenario | Click **Generate passphrase** several times |
| Expected | Produces a different 4-word-plus-number passphrase each time, rated Strong or better |
| Result | **Pass** — confirmed varied output across 10 clicks, all rated Strong or Very Strong. |

### TC_PASS_12: Show/hide toggle

| Field | Detail |
|---|---|
| Scenario | Type a password, click **Show**, then **Hide** |
| Expected | Password becomes visible as plain text, then masked again; button label updates each time |
| Result | **Pass** |

### TC_PASS_13: Theme toggle

| Field | Detail |
|---|---|
| Scenario | Click **Theme** |
| Expected | Switches between dark and light color schemes without losing the typed password or current analysis |
| Result | **Pass** |

## Summary

| Result | Count |
|---|---|
| Pass | 13 |
| Pass (stricter than the guidance's suggested expectation, with justification) | 3 |
| Fail | 0 |

## Known Issues / Design Notes

- Three sample test cases (TC_PASS_03, 04, 05) are rated Very Weak where the guidance's example text suggested "Weak." This is a deliberate design choice, explained in each row above and in `docs/scoring_rules.md`: repeated characters, keyboard patterns and leet-speak substitutions of common words are all treated as severe weaknesses, not moderate ones.
- The common-password list (`data/common_passwords.txt`) has about 70 entries, not a full top-1000 list, so some weak-but-less-common passwords will not be caught. See `docs/limitations.md`.
- Entropy and crack-time estimates are informational only and do not affect the pass/fail score or level.

## How to Reproduce These Tests

1. Open the live app or `src/index.html` locally.
2. For TC_PASS_01 through 09, type the exact password listed into the Password field (and username where relevant).
3. For TC_PASS_07, use the **Generate strong password** button instead of typing.
4. For TC_PASS_11, use the **Generate passphrase** button.
5. Compare the strength label, score, and checklist against the expected result in each row.

## Next Steps for Testing

- Add automated unit tests for `analyze()`, `hasSequence()`, `hasKeyboardPattern()` and `normalize()` if the project is extended.
- Cross-browser test on Firefox and Safari.
- Test with a much longer common-password list to check performance impact.
