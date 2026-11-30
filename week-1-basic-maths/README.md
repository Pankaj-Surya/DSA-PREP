# Week 1 — Basic Maths

Each problem contains two examples followed by Brute, Better, and Optimal approaches. Every approach has an explanation, algorithm, key points, dry run, runnable solution, sample output, and complexity analysis.

In the rendered preview, solution tabs always appear in this order: **Java → JavaScript → TypeScript → Python**, with Java selected initially. The separate original-JavaScript sections have been removed. The reviewed solutions still use your arithmetic methods where appropriate.

[Open the clickable-tab preview](../preview/index.html). Markdown previews show clean, separate language code blocks; the rendered preview provides interactive tabs. <!-- local-preview -->

The build converts standard Markdown language headings into tabs using `docs_hooks.py`. To rebuild the documentation with Python, install `mkdocs-material` and run `python -m mkdocs build` from the repository root. Run `python -m mkdocs serve` for a local browser preview.

Each code tab includes a driver. Run one tab from one approach at a time. Java uses the `Main` class; the other languages print the same sample result directly. Python displays boolean values as `True`/`False`; JavaScript and TypeScript may omit spaces inside printed arrays. These represent the same output.

| S.No | Topic | Problem | LeetCode | GFG | Solution |
| --- | --- | --- | --- | --- | --- |
| 1 | Basic Maths | Count all Digits of a Number |  | [Link](https://www.geeksforgeeks.org/problems/count-total-digits-in-a-number/1) | [Solution](01-count-all-digits-of-a-number.md) |
| 2 | Basic Maths | Count Number of Odd Digits |  |  | [Solution](02-count-number-of-odd-digits.md) |
| 3 | Basic Maths | Reverse a Number | [Link](https://leetcode.com/problems/reverse-integer/) | [Link](https://www.geeksforgeeks.org/problems/reverse-a-string/1) | [Solution](03-reverse-a-number.md) |
| 4 | Basic Maths | Palindrome Number | [Link](https://leetcode.com/problems/palindrome-number/description/) | [Link](https://www.geeksforgeeks.org/problems/palindrome0746/1) | [Solution](04-palindrome-number.md) |
| 5 | Basic Maths | Return the Largest Digit in a Number |  |  | [Solution](05-largest-digit-in-a-number.md) |
| 6 | Basic Maths | Factorial of a Given Number |  | [Link](https://www.geeksforgeeks.org/problems/factorial5739/1) | [Solution](06-factorial-of-a-number.md) |
| 7 | Basic Maths | Check if the Number is Armstrong | [Link](https://leetcode.com/problems/armstrong-number/) | [Link](https://www.geeksforgeeks.org/problems/armstrong-numbers2727/1) | [Solution](07-armstrong-number.md) |
| 8 | Basic Maths | Check for Perfect Number | [Link](https://leetcode.com/problems/perfect-number/) | [Link](https://www.geeksforgeeks.org/problems/perfect-numbers3207/1) | [Solution](08-perfect-number.md) |
| 9 | Basic Maths | Check for Prime Number |  | [Link](https://www.geeksforgeeks.org/problems/prime-number2314/1) | [Solution](09-prime-number.md) |
| 10 | Basic Maths | Count of Prime Numbers till N | [Link](https://leetcode.com/problems/count-primes/) |  | [Solution](10-count-primes-till-n.md) |
| 11 | Basic Maths | GCD of Two Numbers | [Link](https://leetcode.com/problems/find-greatest-common-divisor-of-array/) | [Link](https://www.geeksforgeeks.org/problems/gcd-of-two-numbers3459/1) | [Solution](11-gcd-of-two-numbers.md) |
| 12 | Basic Maths | LCM of Two Numbers | [Link](https://leetcode.com/problems/number-of-subarrays-with-lcm-equal-to-k/) | [Link](https://www.geeksforgeeks.org/problems/lcm-of-two-numbers/1) | [Solution](12-lcm-of-two-numbers.md) |
| 13 | Basic Maths | Divisors of a Number | [Link](https://leetcode.com/problems/number-of-common-factors/) | [Link](https://www.geeksforgeeks.org/problems/all-divisors-of-a-number/1) | [Solution](13-divisors-of-a-number.md) |
| 14 | Basic Maths | Find Fibonacci Number | [Link](https://leetcode.com/problems/fibonacci-number/description/) | [Link](https://www.geeksforgeeks.org/problems/nth-fibonacci-number1335/1) | [Solution](14-fibonacci-number.md) |
| 15 | Basic Maths | Count Common Factors |  |  | [Solution](15-common-factors.md) |

Links are preserved from your sheet. Some point to related variants: Reverse a Number → GFG Reverse a String; GCD → LeetCode array GCD; LCM → LeetCode subarray LCM; Divisors → LeetCode common factors. The descriptions in the individual files define the practice problem. Platform constraints may differ.

## Reading the complexity

- Removing one decimal digit each iteration takes O(d) time, where d is the digit count (equivalently O(log |n|) for |n| >= 2). It does not take O(n) iterations.
- A loop trying every integer up to n takes O(n) time. Stopping at n / 2 still gives O(n); stopping at √n gives O(√n).
- A few counters use O(1) extra space. A decimal string uses O(d), and a sieve uses O(n). Recursive calls also consume space on the call stack.
- “Better” may improve space or a constant factor without changing the time complexity. Some of your first attempts already achieve the recommended bound.
- Start by making the answer correct, then count how much work and storage grow with the input. You do not need to guess the approach label before solving the problem.
