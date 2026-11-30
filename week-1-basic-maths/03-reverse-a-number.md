# Reverse a Number

[Open this problem with clickable language tabs](../preview/03-reverse-a-number.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Reverse decimal digits, preserving the sign and dropping leading zeros in the result. This practice version does not implement the linked platform's 32-bit overflow rule.

**Problem links:** [LeetCode](https://leetcode.com/problems/reverse-integer/) · [GFG](https://www.geeksforgeeks.org/problems/reverse-a-string/1)

## Example 1

**Input:** `reverseNumber(-120)`

**Output:** `-21`

**Explanation:** Reversing the magnitude gives 021, which is 21; restore the negative sign.

## Example 2

**Input:** `reverseNumber(1234)`

**Output:** `4321`

**Explanation:** The digits appear in reverse order.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

Walk the decimal string backwards and build the reversed value.

Multiplying a partially reversed number by 10 shifts its digits one decimal place to the left. Adding the next digit fills the newly opened position.

### Algorithm

1. Save the original sign and convert the magnitude to text.
2. Visit the characters from right to left.
3. Multiply the result by 10 and append the current digit.
4. Restore the sign and return the result.

### Key Points

Save the original sign and convert the magnitude to text. Restore the sign and return the result.

### Dry Run

Input: `reverseNumber(-120)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set sign to 1 | `n=-120, sign=1` |
| 2 | Set sign to -1 | `n=-120, sign=-1` |
| 3 | Set magnitude to the absolute value of n | `n=-120, sign=-1, magnitude=120` |
| 4 | Set s to the decimal text of magnitude | `n=-120, sign=-1, magnitude=120, s='120'` |
| 5 | Set rev to 0 | `n=-120, sign=-1, magnitude=120, s='120', rev=0` |
| 6 | Visit the next value of i: 2 | `n=-120, sign=-1, magnitude=120, s='120', rev=0, i=2` |
| 7 | Set digit to the digit represented by the character at position i in s | `n=-120, sign=-1, magnitude=120, s='120', rev=0, i=2, digit=0` |
| 8 | Visit the next value of i: 1 | `n=-120, sign=-1, magnitude=120, s='120', rev=0, i=1, digit=0` |
| 9 | Set digit to the digit represented by the character at position i in s | `n=-120, sign=-1, magnitude=120, s='120', rev=0, i=1, digit=2` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `-21` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int reverseNumber(int n) {
        int sign = 1;
        if (n < 0) {
            sign = -1;
        }
        int magnitude = Math.abs(n);
        String s = Integer.toString(magnitude);
        int rev = 0;
        for (int i = s.length() - 1; i > -1; i += -1) {
            // Make room for the next digit, then append it.
            int digit = Character.digit(s.charAt(i), 10);
            rev = rev * 10;
            rev = rev + digit;
        }
        return sign * rev;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.reverseNumber(-120));
    }
}
```

#### JavaScript

```javascript
function reverseNumber(n) {
    let sign = 1;
    if (n < 0) {
        sign = -1;
    }
    let magnitude = Math.abs(n);
    let s = String(magnitude);
    let rev = 0;
    for (let i = s.length - 1; i > -1; i += -1) {
        // Make room for the next digit, then append it.
        let digit = Number(s[i]);
        rev = rev * 10;
        rev = rev + digit;
    }
    return sign * rev;
}

// Driver code
console.log(JSON.stringify(reverseNumber(-120)));
```

#### TypeScript

```typescript
function reverseNumber(n: number): number {
    let sign: number = 1;
    if (n < 0) {
        sign = -1;
    }
    let magnitude: number = Math.abs(n);
    let s: string = String(magnitude);
    let rev: number = 0;
    for (let i = s.length - 1; i > -1; i += -1) {
        // Make room for the next digit, then append it.
        let digit: number = Number(s[i]);
        rev = rev * 10;
        rev = rev + digit;
    }
    return sign * rev;
}

// Driver code
console.log(JSON.stringify(reverseNumber(-120)));
```

#### Python

```python
def reverseNumber(n: int) -> int:
    sign: int = 1
    if n < 0:
        sign = -1
    magnitude: int = abs(n)
    s: str = str(magnitude)
    rev: int = 0
    for i in range(len(s) - 1, -1, -1):
        # Make room for the next digit, then append it.
        digit: int = int(s[i])
        rev = rev * 10
        rev = rev + digit
    return sign * rev

# Driver code
if __name__ == "__main__":
    print(reverseNumber(-120))
```

**Output:**

```text
-21
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(d).

## Better Approach

### Approach

Append each last digit to rev and restore the sign.

Multiplying a partially reversed number by 10 shifts its digits one decimal place to the left. Adding the next digit fills the newly opened position.

### Algorithm

1. Save the sign and work with the absolute value.
2. Initialize the reversed value to 0.
3. Append n % 10 using rev = rev * 10 + digit.
4. Remove the last input digit and repeat.
5. Restore the sign and return rev.

### Key Points

Save the sign and work with the absolute value. Restore the sign and return rev.

### Dry Run

Input: `reverseNumber(-120)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set sign to 1 | `n=-120, sign=1` |
| 2 | Set sign to -1 | `n=-120, sign=-1` |
| 3 | Set n to the absolute value of n | `n=120, sign=-1` |
| 4 | Set rev to 0 | `n=120, sign=-1, rev=0` |
| 5 | Set digit to the remainder of n divided by 10 | `n=120, sign=-1, rev=0, digit=0` |
| 6 | Set n to the integer quotient of n divided by 10 | `n=12, sign=-1, rev=0, digit=0` |
| 7 | Set digit to the remainder of n divided by 10 | `n=12, sign=-1, rev=0, digit=2` |
| 8 | Set rev to rev + digit | `n=12, sign=-1, rev=2, digit=2` |
| 9 | Set n to the integer quotient of n divided by 10 | `n=1, sign=-1, rev=2, digit=2` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `-21` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int reverseNumber(int n) {
        int sign = 1;
        if (n < 0) {
            sign = -1;
        }
        // Ignore the sign while processing decimal digits.
        n = Math.abs(n);
        int rev = 0;
        while (n > 0) {
            // Make room for the next digit, then append it.
            int digit = n % 10;
            rev = rev * 10;
            rev = rev + digit;
            n = n / 10;
        }
        return sign * rev;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.reverseNumber(-120));
    }
}
```

#### JavaScript

```javascript
function reverseNumber(n) {
    let sign = 1;
    if (n < 0) {
        sign = -1;
    }
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    let rev = 0;
    while (n > 0) {
        // Make room for the next digit, then append it.
        let digit = n % 10;
        rev = rev * 10;
        rev = rev + digit;
        n = Math.floor(n / 10);
    }
    return sign * rev;
}

// Driver code
console.log(JSON.stringify(reverseNumber(-120)));
```

#### TypeScript

```typescript
function reverseNumber(n: number): number {
    let sign: number = 1;
    if (n < 0) {
        sign = -1;
    }
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    let rev: number = 0;
    while (n > 0) {
        // Make room for the next digit, then append it.
        let digit: number = n % 10;
        rev = rev * 10;
        rev = rev + digit;
        n = Math.floor(n / 10);
    }
    return sign * rev;
}

// Driver code
console.log(JSON.stringify(reverseNumber(-120)));
```

#### Python

```python
def reverseNumber(n: int) -> int:
    sign: int = 1
    if n < 0:
        sign = -1
    # Ignore the sign while processing decimal digits.
    n = abs(n)
    rev: int = 0
    while n > 0:
        # Make room for the next digit, then append it.
        digit: int = n % 10
        rev = rev * 10
        rev = rev + digit
        n = n // 10
    return sign * rev

# Driver code
if __name__ == "__main__":
    print(reverseNumber(-120))
```

**Output:**

```text
-21
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(1).

## Optimal Approach

### Approach

Same arithmetic solution; all digits must be processed.

Multiplying a partially reversed number by 10 shifts its digits one decimal place to the left. Adding the next digit fills the newly opened position.

### Algorithm

1. Use the same arithmetic reversal as the better approach.
2. Process every digit once without storing a string.
3. Restore the original sign before returning.

### Key Points

Use the same arithmetic reversal as the better approach. Restore the original sign before returning. This uses the same algorithm as the better approach; a distinct improvement is not claimed.

### Dry Run

Input: `reverseNumber(-120)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set sign to 1 | `n=-120, sign=1` |
| 2 | Set sign to -1 | `n=-120, sign=-1` |
| 3 | Set n to the absolute value of n | `n=120, sign=-1` |
| 4 | Set rev to 0 | `n=120, sign=-1, rev=0` |
| 5 | Set digit to the remainder of n divided by 10 | `n=120, sign=-1, rev=0, digit=0` |
| 6 | Set n to the integer quotient of n divided by 10 | `n=12, sign=-1, rev=0, digit=0` |
| 7 | Set digit to the remainder of n divided by 10 | `n=12, sign=-1, rev=0, digit=2` |
| 8 | Set rev to rev + digit | `n=12, sign=-1, rev=2, digit=2` |
| 9 | Set n to the integer quotient of n divided by 10 | `n=1, sign=-1, rev=2, digit=2` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `-21` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int reverseNumber(int n) {
        int sign = 1;
        if (n < 0) {
            sign = -1;
        }
        // Ignore the sign while processing decimal digits.
        n = Math.abs(n);
        int rev = 0;
        while (n > 0) {
            // Make room for the next digit, then append it.
            int digit = n % 10;
            rev = rev * 10;
            rev = rev + digit;
            n = n / 10;
        }
        return sign * rev;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.reverseNumber(-120));
    }
}
```

#### JavaScript

```javascript
function reverseNumber(n) {
    let sign = 1;
    if (n < 0) {
        sign = -1;
    }
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    let rev = 0;
    while (n > 0) {
        // Make room for the next digit, then append it.
        let digit = n % 10;
        rev = rev * 10;
        rev = rev + digit;
        n = Math.floor(n / 10);
    }
    return sign * rev;
}

// Driver code
console.log(JSON.stringify(reverseNumber(-120)));
```

#### TypeScript

```typescript
function reverseNumber(n: number): number {
    let sign: number = 1;
    if (n < 0) {
        sign = -1;
    }
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    let rev: number = 0;
    while (n > 0) {
        // Make room for the next digit, then append it.
        let digit: number = n % 10;
        rev = rev * 10;
        rev = rev + digit;
        n = Math.floor(n / 10);
    }
    return sign * rev;
}

// Driver code
console.log(JSON.stringify(reverseNumber(-120)));
```

#### Python

```python
def reverseNumber(n: int) -> int:
    sign: int = 1
    if n < 0:
        sign = -1
    # Ignore the sign while processing decimal digits.
    n = abs(n)
    rev: int = 0
    while n > 0:
        # Make room for the next digit, then append it.
        digit: int = n % 10
        rev = rev * 10
        rev = rev + digit
        n = n // 10
    return sign * rev

# Driver code
if __name__ == "__main__":
    print(reverseNumber(-120))
```

**Output:**

```text
-21
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(1).
