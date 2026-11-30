# Count all Digits of a Number

[Open this problem with clickable language tabs](../preview/01-count-all-digits-of-a-number.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Count decimal digits of an integer, ignoring its sign. Zero has one digit.

**Problem links:** [GFG](https://www.geeksforgeeks.org/problems/count-total-digits-in-a-number/1)

## Example 1

**Input:** `countDigits(-980)`

**Output:** `3`

**Explanation:** Only 9, 8, and 0 are digits; the minus sign is ignored.

## Example 2

**Input:** `countDigits(1567)`

**Output:** `4`

**Explanation:** The four digits are 1, 5, 6, and 7.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

Convert the magnitude to a string and measure its length.

Integer division by 10 removes the rightmost decimal digit. A string represents exactly the same digits as characters. In either representation, the sign does not contribute to the answer.

### Algorithm

1. Take the absolute value to ignore the sign.
2. Convert the number into decimal text.
3. Return the number of characters in that text.

### Key Points

Take the absolute value to ignore the sign. Return the number of characters in that text. Zero has one digit. The sign never counts as a digit.

### Dry Run

Input: `countDigits(-980)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set magnitude to the absolute value of n | `n=-980, magnitude=980` |
| 2 | Set digitsText to the decimal text of magnitude | `n=-980, magnitude=980, digitsText='980'` |
| 3 | Set digitCount to the length of digitsText | `n=-980, magnitude=980, digitsText='980', digitCount=3` |
| Result | Return | `3` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int countDigits(int n) {
        int magnitude = Math.abs(n);
        String digitsText = Integer.toString(magnitude);
        int digitCount = digitsText.length();
        return digitCount;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.countDigits(-980));
    }
}
```

#### JavaScript

```javascript
function countDigits(n) {
    let magnitude = Math.abs(n);
    let digitsText = String(magnitude);
    let digitCount = digitsText.length;
    return digitCount;
}

// Driver code
console.log(JSON.stringify(countDigits(-980)));
```

#### TypeScript

```typescript
function countDigits(n: number): number {
    let magnitude: number = Math.abs(n);
    let digitsText: string = String(magnitude);
    let digitCount: number = digitsText.length;
    return digitCount;
}

// Driver code
console.log(JSON.stringify(countDigits(-980)));
```

#### Python

```python
def countDigits(n: int) -> int:
    magnitude: int = abs(n)
    digitsText: str = str(magnitude)
    digitCount: int = len(digitsText)
    return digitCount

# Driver code
if __name__ == "__main__":
    print(countDigits(-980))
```

**Output:**

```text
3
```

### Complexity Analysis

- **Time Complexity:** O(d), because converting the number to text processes its d decimal digits.
- **Space Complexity:** O(d), because the decimal string stores d characters.

## Better Approach

### Approach

Remove one digit with integer division and count the steps.

Integer division by 10 removes the rightmost decimal digit. A string represents exactly the same digits as characters. In either representation, the sign does not contribute to the answer.

### Algorithm

1. Take the absolute value.
2. Return 1 immediately for zero.
3. Start count at 0.
4. While the number is positive, divide it by 10 using integer division and increase count.
5. Return count when no digits remain.

### Key Points

Take the absolute value. Return count when no digits remain. Zero has one digit. The sign never counts as a digit.

### Dry Run

Input: `countDigits(-980)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set n to the absolute value of n | `n=980` |
| 2 | Set count to 0 | `n=980, count=0` |
| 3 | Set n to the integer quotient of n divided by 10 | `n=98, count=0` |
| 4 | Set count to count + 1 | `n=98, count=1` |
| 5 | Set n to the integer quotient of n divided by 10 | `n=9, count=1` |
| 6 | Set count to count + 1 | `n=9, count=2` |
| 7 | Set n to the integer quotient of n divided by 10 | `n=0, count=2` |
| 8 | Set count to count + 1 | `n=0, count=3` |
| Result | Return | `3` |

### Solution

#### Java

```java
class Solution {
    public static int countDigits(int n) {
        // Ignore the sign while processing decimal digits.
        n = Math.abs(n);
        if (n == 0) {
            return 1;
        }
        int count = 0;
        while (n > 0) {
            n = n / 10;
            count = count + 1;
        }
        return count;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.countDigits(-980));
    }
}
```

#### JavaScript

```javascript
function countDigits(n) {
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    if (n === 0) {
        return 1;
    }
    let count = 0;
    while (n > 0) {
        n = Math.floor(n / 10);
        count = count + 1;
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countDigits(-980)));
```

#### TypeScript

```typescript
function countDigits(n: number): number {
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    if (n === 0) {
        return 1;
    }
    let count: number = 0;
    while (n > 0) {
        n = Math.floor(n / 10);
        count = count + 1;
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countDigits(-980)));
```

#### Python

```python
def countDigits(n: int) -> int:
    # Ignore the sign while processing decimal digits.
    n = abs(n)
    if n == 0:
        return 1
    count = 0
    while n > 0:
        n = n // 10
        count = count + 1
    return count

# Driver code
if __name__ == "__main__":
    print(countDigits(-980))
```

**Output:**

```text
3
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(1).

## Optimal Approach

### Approach

Use the same exact division algorithm. There is no need to invent a third algorithm: this avoids logarithm rounding near powers of ten. A logarithm formula is O(1) under a fixed-width arithmetic model, but is not the general exact-integer recommendation.

Integer division by 10 removes the rightmost decimal digit. A string represents exactly the same digits as characters. In either representation, the sign does not contribute to the answer.

### Algorithm

1. Use the same exact arithmetic method as the better approach.
2. Handle zero, then repeatedly remove one digit and count the removals.
3. Return the count; no string or floating-point logarithm is needed.

### Key Points

Use the same exact arithmetic method as the better approach. Return the count; no string or floating-point logarithm is needed. This uses the same algorithm as the better approach; a distinct improvement is not claimed. Zero has one digit. The sign never counts as a digit.

### Dry Run

Input: `countDigits(-980)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set n to the absolute value of n | `n=980` |
| 2 | Set count to 0 | `n=980, count=0` |
| 3 | Set n to the integer quotient of n divided by 10 | `n=98, count=0` |
| 4 | Set count to count + 1 | `n=98, count=1` |
| 5 | Set n to the integer quotient of n divided by 10 | `n=9, count=1` |
| 6 | Set count to count + 1 | `n=9, count=2` |
| 7 | Set n to the integer quotient of n divided by 10 | `n=0, count=2` |
| 8 | Set count to count + 1 | `n=0, count=3` |
| Result | Return | `3` |

### Solution

#### Java

```java
class Solution {
    public static int countDigits(int n) {
        // Ignore the sign while processing decimal digits.
        n = Math.abs(n);
        if (n == 0) {
            return 1;
        }
        int count = 0;
        while (n > 0) {
            n = n / 10;
            count = count + 1;
        }
        return count;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.countDigits(-980));
    }
}
```

#### JavaScript

```javascript
function countDigits(n) {
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    if (n === 0) {
        return 1;
    }
    let count = 0;
    while (n > 0) {
        n = Math.floor(n / 10);
        count = count + 1;
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countDigits(-980)));
```

#### TypeScript

```typescript
function countDigits(n: number): number {
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    if (n === 0) {
        return 1;
    }
    let count: number = 0;
    while (n > 0) {
        n = Math.floor(n / 10);
        count = count + 1;
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countDigits(-980)));
```

#### Python

```python
def countDigits(n: int) -> int:
    # Ignore the sign while processing decimal digits.
    n = abs(n)
    if n == 0:
        return 1
    count = 0
    while n > 0:
        n = n // 10
        count = count + 1
    return count

# Driver code
if __name__ == "__main__":
    print(countDigits(-980))
```

**Output:**

```text
3
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(1).
