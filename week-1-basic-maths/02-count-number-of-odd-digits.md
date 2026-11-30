# Count Number of Odd Digits

[Open this problem with clickable language tabs](../preview/02-count-number-of-odd-digits.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Count odd decimal digits, ignoring the sign.



## Example 1

**Input:** `countOddDigits(12345)`

**Output:** `3`

**Explanation:** The odd digits are 1, 3, and 5.

## Example 2

**Input:** `countOddDigits(2468)`

**Output:** `0`

**Explanation:** Every digit is even.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

Read each character of the decimal string and count odd digits.

The remainder modulo 10 is the current last digit. Its remainder modulo 2 tells us whether it is odd. Removing the inspected digit ensures each position is counted once.

### Algorithm

1. Convert the magnitude into decimal text.
2. Convert each character back to a digit.
3. Increase the count when that digit has remainder 1 on division by 2.
4. Return the count.

### Key Points

Convert the magnitude into decimal text. Return the count.

### Dry Run

Input: `countOddDigits(12345)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set magnitude to the absolute value of n | `n=12345, magnitude=12345` |
| 2 | Set s to the decimal text of magnitude | `n=12345, magnitude=12345, s='12345'` |
| 3 | Set count to 0 | `n=12345, magnitude=12345, s='12345', count=0` |
| 4 | Visit the next value of i: 0 | `n=12345, magnitude=12345, s='12345', count=0, i=0` |
| 5 | Set digit to the digit represented by the character at position i in s | `n=12345, magnitude=12345, s='12345', count=0, i=0, digit=1` |
| 6 | Set count to count + 1 | `n=12345, magnitude=12345, s='12345', count=1, i=0, digit=1` |
| 7 | Visit the next value of i: 1 | `n=12345, magnitude=12345, s='12345', count=1, i=1, digit=1` |
| 8 | Set digit to the digit represented by the character at position i in s | `n=12345, magnitude=12345, s='12345', count=1, i=1, digit=2` |
| 9 | Visit the next value of i: 2 | `n=12345, magnitude=12345, s='12345', count=1, i=2, digit=2` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `3` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int countOddDigits(int n) {
        int magnitude = Math.abs(n);
        String s = Integer.toString(magnitude);
        int count = 0;
        for (int i = 0; i < s.length(); i += 1) {
            int digit = Character.digit(s.charAt(i), 10);
            if (digit % 2 != 0) {
                count = count + 1;
            }
        }
        return count;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.countOddDigits(12345));
    }
}
```

#### JavaScript

```javascript
function countOddDigits(n) {
    let magnitude = Math.abs(n);
    let s = String(magnitude);
    let count = 0;
    for (let i = 0; i < s.length; i += 1) {
        let digit = Number(s[i]);
        if (digit % 2 != 0) {
            count = count + 1;
        }
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countOddDigits(12345)));
```

#### TypeScript

```typescript
function countOddDigits(n: number): number {
    let magnitude: number = Math.abs(n);
    let s: string = String(magnitude);
    let count: number = 0;
    for (let i = 0; i < s.length; i += 1) {
        let digit: number = Number(s[i]);
        if (digit % 2 != 0) {
            count = count + 1;
        }
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countOddDigits(12345)));
```

#### Python

```python
def countOddDigits(n: int) -> int:
    magnitude: int = abs(n)
    s: str = str(magnitude)
    count: int = 0
    for i in range(len(s)):
        digit: int = int(s[i])
        if digit % 2 != 0:
            count = count + 1
    return count

# Driver code
if __name__ == "__main__":
    print(countOddDigits(12345))
```

**Output:**

```text
3
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(d).

## Better Approach

### Approach

Inspect n % 10, then remove that digit.

The remainder modulo 10 is the current last digit. Its remainder modulo 2 tells us whether it is odd. Removing the inspected digit ensures each position is counted once.

### Algorithm

1. Make the input non-negative and initialize count to 0.
2. Extract the last digit with n % 10.
3. Count it if it is odd, then remove it with integer division by 10.
4. Repeat until no digits remain, then return count.

### Key Points

Make the input non-negative and initialize count to 0. Repeat until no digits remain, then return count.

### Dry Run

Input: `countOddDigits(12345)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set count to 0 | `n=12345, count=0` |
| 2 | Set digit to the remainder of n divided by 10 | `n=12345, count=0, digit=5` |
| 3 | Set count to count + 1 | `n=12345, count=1, digit=5` |
| 4 | Set n to the integer quotient of n divided by 10 | `n=1234, count=1, digit=5` |
| 5 | Set digit to the remainder of n divided by 10 | `n=1234, count=1, digit=4` |
| 6 | Set n to the integer quotient of n divided by 10 | `n=123, count=1, digit=4` |
| 7 | Set digit to the remainder of n divided by 10 | `n=123, count=1, digit=3` |
| 8 | Set count to count + 1 | `n=123, count=2, digit=3` |
| 9 | Set n to the integer quotient of n divided by 10 | `n=12, count=2, digit=3` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `3` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int countOddDigits(int n) {
        // Ignore the sign while processing decimal digits.
        n = Math.abs(n);
        int count = 0;
        while (n > 0) {
            int digit = n % 10;
            if (digit % 2 != 0) {
                count = count + 1;
            }
            n = n / 10;
        }
        return count;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.countOddDigits(12345));
    }
}
```

#### JavaScript

```javascript
function countOddDigits(n) {
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    let count = 0;
    while (n > 0) {
        let digit = n % 10;
        if (digit % 2 != 0) {
            count = count + 1;
        }
        n = Math.floor(n / 10);
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countOddDigits(12345)));
```

#### TypeScript

```typescript
function countOddDigits(n: number): number {
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    let count: number = 0;
    while (n > 0) {
        let digit: number = n % 10;
        if (digit % 2 != 0) {
            count = count + 1;
        }
        n = Math.floor(n / 10);
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countOddDigits(12345)));
```

#### Python

```python
def countOddDigits(n: int) -> int:
    # Ignore the sign while processing decimal digits.
    n = abs(n)
    count: int = 0
    while n > 0:
        digit: int = n % 10
        if digit % 2 != 0:
            count = count + 1
        n = n // 10
    return count

# Driver code
if __name__ == "__main__":
    print(countOddDigits(12345))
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

The better solution is also optimal for digit-by-digit inspection: every digit may change the count.

The remainder modulo 10 is the current last digit. Its remainder modulo 2 tells us whether it is odd. Removing the inspected digit ensures each position is counted once.

### Algorithm

1. Use the arithmetic scan from the better approach.
2. Inspect every digit because any one of them may be odd.
3. Return the total using only a counter and the current number.

### Key Points

Use the arithmetic scan from the better approach. Return the total using only a counter and the current number. This uses the same algorithm as the better approach; a distinct improvement is not claimed.

### Dry Run

Input: `countOddDigits(12345)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set count to 0 | `n=12345, count=0` |
| 2 | Set digit to the remainder of n divided by 10 | `n=12345, count=0, digit=5` |
| 3 | Set count to count + 1 | `n=12345, count=1, digit=5` |
| 4 | Set n to the integer quotient of n divided by 10 | `n=1234, count=1, digit=5` |
| 5 | Set digit to the remainder of n divided by 10 | `n=1234, count=1, digit=4` |
| 6 | Set n to the integer quotient of n divided by 10 | `n=123, count=1, digit=4` |
| 7 | Set digit to the remainder of n divided by 10 | `n=123, count=1, digit=3` |
| 8 | Set count to count + 1 | `n=123, count=2, digit=3` |
| 9 | Set n to the integer quotient of n divided by 10 | `n=12, count=2, digit=3` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `3` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int countOddDigits(int n) {
        // Ignore the sign while processing decimal digits.
        n = Math.abs(n);
        int count = 0;
        while (n > 0) {
            int digit = n % 10;
            if (digit % 2 != 0) {
                count = count + 1;
            }
            n = n / 10;
        }
        return count;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.countOddDigits(12345));
    }
}
```

#### JavaScript

```javascript
function countOddDigits(n) {
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    let count = 0;
    while (n > 0) {
        let digit = n % 10;
        if (digit % 2 != 0) {
            count = count + 1;
        }
        n = Math.floor(n / 10);
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countOddDigits(12345)));
```

#### TypeScript

```typescript
function countOddDigits(n: number): number {
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    let count: number = 0;
    while (n > 0) {
        let digit: number = n % 10;
        if (digit % 2 != 0) {
            count = count + 1;
        }
        n = Math.floor(n / 10);
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countOddDigits(12345)));
```

#### Python

```python
def countOddDigits(n: int) -> int:
    # Ignore the sign while processing decimal digits.
    n = abs(n)
    count: int = 0
    while n > 0:
        digit: int = n % 10
        if digit % 2 != 0:
            count = count + 1
        n = n // 10
    return count

# Driver code
if __name__ == "__main__":
    print(countOddDigits(12345))
```

**Output:**

```text
3
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(1).
