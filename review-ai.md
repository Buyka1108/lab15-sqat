# PR #1 — AI Code Review

- Student: Ж.Буянхишиг
- Student ID: B232270114
- Mode: Solo
- PR: https://github.com/Buyka1108/lab15-sqat/pull/1
- Reviewed commit: 649c9ed
- AI tools: Sourcery AI, ChatGPT

## 1. Sourcery AI — Raw finding

Severity: Medium
Title: Large results wrap silently

When operands produce a product outside the int range,
or division is Integer.MIN_VALUE / -1, a * b and a / b
use Java int arithmetic, so out-of-range products and
Integer.MIN_VALUE / -1 return wrapped values instead
of the mathematical result; callers receive an incorrect
answer without an error.

Detect these overflow cases and reject them explicitly,
or use a result type that can represent the full
mathematical result.

Location: Calculator.java:20, Calculator.java:28

## 2. ChatGPT — Checklist review

### Correctness
Multiply and divide satisfy the stated requirements.
Division by zero throws IllegalArgumentException.
Integer overflow remains possible in multiplication
and Integer.MIN_VALUE / -1 division.

### Tests
The original four tests are preserved.
Seven additional tests cover multiplication, division,
negative values, zero, truncation and exceptions.
The zero numerator boundary test was added after review.
All 11 tests passed locally.

### Readability
Method and test names are understandable.
Methods are short and perform one responsibility.
No unnecessary duplicated implementation was found.

### Security
No hardcoded credentials or tokens were found in
the reviewed Java changes.
Division by zero is explicitly handled.

### Design
Both operations belong in the Calculator class.
The int return type follows the required signatures.
Overflow handling is not specified by the assignment.

### Process
The PR contains What, Why and How tested sections.
Commit messages describe the changes.
Required GitHub Actions build passed.
Direct push protection was verified.

## 3. Author decisions

| Finding | Decision | Reason |
|---|---|---|
| Integer multiplication overflow | Reject | Overflow handling is outside the stated requirements. |
| Integer.MIN_VALUE / -1 overflow | Reject | Preserve standard Java int behavior. |
| Missing zero numerator test | Accept | Added divideZeroNumerator in commit 649c9ed. |

## 4. Self-review and AI comparison

| Finding | Self-review | Sourcery AI | Result |
|---|---|---|---|
| Multiplication overflow | Yes | Yes | Reject |
| Division overflow | No | Yes | Reject |
| Missing zero numerator test | Yes | No | Fixed |

Self-review was performed with ChatGPT assistance.
Sourcery reported one combined overflow finding.
The finding is technically valid, although the required
specification does not define overflow handling.
Confirmed false positives: 0 out of 1 (0%).
Rejecting an out-of-scope finding does not make it false.

## 5. Conclusion

AI review identified a real integer overflow risk.
The self-review also identified a missing boundary test.
The accepted test improvement increased the test count
from 10 to 11.
CI confirmed that the tests and coverage gate passed.
Review and automated checks complement each other.
The sample is too small to generalize the false-positive rate.
