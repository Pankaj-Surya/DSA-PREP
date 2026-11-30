# Palindrome Number

[Open this problem with clickable language tabs](../preview/04-palindrome-number.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Return whether an integer reads the same forwards and backwards. Negative integers are not palindromes.

**Problem links:** [LeetCode](https://leetcode.com/problems/palindrome-number/description/) · [GFG](https://www.geeksforgeeks.org/problems/palindrome0746/1)

## Example 1

**Input:** `isPalindrome(1221)`

**Output:** `true`

**Explanation:** Reading 1221 from either end gives the same sequence.

## Example 2

**Input:** `isPalindrome(-121)`

**Output:** `false`

**Explanation:** Under this problem’s contract, negative integers are not palindromes.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

Convert to a string and compare opposite characters.

A palindrome has matching digits at equal distances from the two ends. Comparing characters, a complete reversal, or two numeric halves all checks this same property.

### Algorithm

1. Reject negative numbers.
2. Convert the number to text.
3. Compare the first and last characters, then move inward.
4. Return false at a mismatch, otherwise return true.

### Key Points

Reject negative numbers. Return false at a mismatch, otherwise return true.

### Dry Run

Input: `isPalindrome(1221)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set s to the decimal text of n | `n=1221, s='1221'` |
| 2 | Visit the next value of i: 0 | `n=1221, s='1221', i=0` |
| 3 | Find the matching position from the right: text length minus 1 minus i | `n=1221, s='1221', i=0, rightIndex=3` |
| 4 | Visit the next value of i: 1 | `n=1221, s='1221', i=1, rightIndex=3` |
| 5 | Find the matching position from the right: text length minus 1 minus i | `n=1221, s='1221', i=1, rightIndex=2` |
| Result | Return | `true` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static boolean isPalindrome(int n) {
        if (n < 0) {
            return false;
        }
        String s = Integer.toString(n);
        for (int i = 0; i < s.length() / 2; i += 1) {
            int rightIndex = s.length() - 1 - i;
            if (s.charAt(i) != s.charAt(rightIndex)) {
                return false;
            }
        }
        return true;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.isPalindrome(1221));
    }
}
```

#### JavaScript

```javascript
function isPalindrome(n) {
    if (n < 0) {
        return false;
    }
    let s = String(n);
    for (let i = 0; i < Math.floor(s.length / 2); i += 1) {
        let rightIndex = s.length - 1 - i;
        if (s[i] != s[rightIndex]) {
            return false;
        }
    }
    return true;
}

// Driver code
console.log(JSON.stringify(isPalindrome(1221)));
```

#### TypeScript

```typescript
function isPalindrome(n: number): boolean {
    if (n < 0) {
        return false;
    }
    let s: string = String(n);
    for (let i = 0; i < Math.floor(s.length / 2); i += 1) {
        let rightIndex: number = s.length - 1 - i;
        if (s[i] != s[rightIndex]) {
            return false;
        }
    }
    return true;
}

// Driver code
console.log(JSON.stringify(isPalindrome(1221)));
```

#### Python

```python
def isPalindrome(n: int) -> bool:
    if n < 0:
        return False
    s: str = str(n)
    for i in range(len(s) // 2):
        rightIndex: int = len(s) - 1 - i
        if s[i] != s[rightIndex]:
            return False
    return True

# Driver code
if __name__ == "__main__":
    print(isPalindrome(1221))
```

**Output:**

```text
true
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(d).

## Better Approach

### Approach

The reversal approach, with the sign guard and the complete reverseNumber helper included.

A palindrome has matching digits at equal distances from the two ends. Comparing characters, a complete reversal, or two numeric halves all checks this same property.

### Algorithm

1. Reject negative numbers before reversing.
2. Reverse all digits with the included helper.
3. Compare the reversed value with the original input.

### Key Points

Reject negative numbers before reversing. Compare the reversed value with the original input.

### Dry Run

Input: `isPalindrome(1221)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set reversedNumber to reverseNumber(n) | `n=1221, reversedNumber=1221` |
| Result | Return | `true` |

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

    public static boolean isPalindrome(int n) {
        if (n < 0) {
            return false;
        }
        int reversedNumber = reverseNumber(n);
        return reversedNumber == n;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.isPalindrome(1221));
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

function isPalindrome(n) {
    if (n < 0) {
        return false;
    }
    let reversedNumber = reverseNumber(n);
    return reversedNumber == n;
}

// Driver code
console.log(JSON.stringify(isPalindrome(1221)));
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

function isPalindrome(n: number): boolean {
    if (n < 0) {
        return false;
    }
    let reversedNumber: number = reverseNumber(n);
    return reversedNumber == n;
}

// Driver code
console.log(JSON.stringify(isPalindrome(1221)));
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

def isPalindrome(n: int) -> bool:
    if n < 0:
        return False
    reversedNumber: int = reverseNumber(n)
    return reversedNumber == n

# Driver code
if __name__ == "__main__":
    print(isPalindrome(1221))
```

**Output:**

```text
true
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(1).

## Optimal Approach

### Approach

Reverse only half the digits. Remove the middle digit of the reversed half for odd lengths. Reject nonzero numbers ending in zero first. This saves work but keeps the same asymptotic bound.

A palindrome has matching digits at equal distances from the two ends. Comparing characters, a complete reversal, or two numeric halves all checks this same property.

### Algorithm

1. Reject negatives and nonzero numbers ending in zero.
2. Build a reversed suffix until it contains at least half the digits.
3. For an even digit count, compare both halves directly.
4. For an odd digit count, discard the middle digit from the reversed half before comparing.

### Key Points

Reject negatives and nonzero numbers ending in zero. For an odd digit count, discard the middle digit from the reversed half before comparing.

### Dry Run

Input: `isPalindrome(1221)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set lastDigit to the remainder of n divided by 10 | `n=1221, lastDigit=1` |
| 2 | Set half to 0 | `n=1221, lastDigit=1, half=0` |
| 3 | Set digit to the remainder of n divided by 10 | `n=1221, lastDigit=1, half=0, digit=1` |
| 4 | Set half to half + digit | `n=1221, lastDigit=1, half=1, digit=1` |
| 5 | Set n to the integer quotient of n divided by 10 | `n=122, lastDigit=1, half=1, digit=1` |
| 6 | Set digit to the remainder of n divided by 10 | `n=122, lastDigit=1, half=1, digit=2` |
| 7 | Set half to half * 10 | `n=122, lastDigit=1, half=10, digit=2` |
| 8 | Set half to half + digit | `n=122, lastDigit=1, half=12, digit=2` |
| 9 | Set n to the integer quotient of n divided by 10 | `n=12, lastDigit=1, half=12, digit=2` |
| Result | Return | `true` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static boolean isPalindrome(int n) {
        if (n < 0) {
            return false;
        }
        int lastDigit = n % 10;
        if (n != 0 && lastDigit == 0) {
            return false;
        }
        int half = 0;
        while (n > half) {
            int digit = n % 10;
            half = half * 10;
            half = half + digit;
            n = n / 10;
        }
        if (n == half) {
            return true;
        }
        int halfWithoutMiddle = half / 10;
        return n == halfWithoutMiddle;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.isPalindrome(1221));
    }
}
```

#### JavaScript

```javascript
function isPalindrome(n) {
    if (n < 0) {
        return false;
    }
    let lastDigit = n % 10;
    if (n != 0 && lastDigit == 0) {
        return false;
    }
    let half = 0;
    while (n > half) {
        let digit = n % 10;
        half = half * 10;
        half = half + digit;
        n = Math.floor(n / 10);
    }
    if (n == half) {
        return true;
    }
    let halfWithoutMiddle = Math.floor(half / 10);
    return n == halfWithoutMiddle;
}

// Driver code
console.log(JSON.stringify(isPalindrome(1221)));
```

#### TypeScript

```typescript
function isPalindrome(n: number): boolean {
    if (n < 0) {
        return false;
    }
    let lastDigit: number = n % 10;
    if (n != 0 && lastDigit == 0) {
        return false;
    }
    let half: number = 0;
    while (n > half) {
        let digit: number = n % 10;
        half = half * 10;
        half = half + digit;
        n = Math.floor(n / 10);
    }
    if (n == half) {
        return true;
    }
    let halfWithoutMiddle: number = Math.floor(half / 10);
    return n == halfWithoutMiddle;
}

// Driver code
console.log(JSON.stringify(isPalindrome(1221)));
```

#### Python

```python
def isPalindrome(n: int) -> bool:
    if n < 0:
        return False
    lastDigit: int = n % 10
    if n != 0 and lastDigit == 0:
        return False
    half: int = 0
    while n > half:
        digit: int = n % 10
        half = half * 10
        half = half + digit
        n = n // 10
    if n == half:
        return True
    halfWithoutMiddle: int = half // 10
    return n == halfWithoutMiddle

# Driver code
if __name__ == "__main__":
    print(isPalindrome(1221))
```

**Output:**

```text
true
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(1).
