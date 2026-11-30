# Return the Largest Digit in a Number

[Open this problem with clickable language tabs](../preview/05-largest-digit-in-a-number.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Return the largest decimal digit, ignoring the sign.



## Example 1

**Input:** `largestDigit(58321)`

**Output:** `8`

**Explanation:** 8 is larger than each other digit in 58321.

## Example 2

**Input:** `largestDigit(-482)`

**Output:** `8`

**Explanation:** The sign is ignored; the largest of 4, 8, and 2 is 8.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

Read decimal characters and retain the largest digit.

After each inspection, largest stores the maximum among the digits seen so far. Updating it with the next digit keeps this property true.

### Algorithm

1. Convert the magnitude into text and start largest at 0.
2. Read each character as a digit.
3. Keep the larger of largest and the new digit.
4. Return largest.

### Key Points

Convert the magnitude into text and start largest at 0. Return largest.

### Dry Run

Input: `largestDigit(58321)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set magnitude to the absolute value of n | `n=58321, magnitude=58321` |
| 2 | Set s to the decimal text of magnitude | `n=58321, magnitude=58321, s='58321'` |
| 3 | Set largest to 0 | `n=58321, magnitude=58321, s='58321', largest=0` |
| 4 | Visit the next value of i: 0 | `n=58321, magnitude=58321, s='58321', largest=0, i=0` |
| 5 | Set digit to the digit represented by the character at position i in s | `n=58321, magnitude=58321, s='58321', largest=0, i=0, digit=5` |
| 6 | Set largest to digit | `n=58321, magnitude=58321, s='58321', largest=5, i=0, digit=5` |
| 7 | Visit the next value of i: 1 | `n=58321, magnitude=58321, s='58321', largest=5, i=1, digit=5` |
| 8 | Set digit to the digit represented by the character at position i in s | `n=58321, magnitude=58321, s='58321', largest=5, i=1, digit=8` |
| 9 | Set largest to digit | `n=58321, magnitude=58321, s='58321', largest=8, i=1, digit=8` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `8` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int largestDigit(int n) {
        int magnitude = Math.abs(n);
        String s = Integer.toString(magnitude);
        int largest = 0;
        for (int i = 0; i < s.length(); i += 1) {
            int digit = Character.digit(s.charAt(i), 10);
            if (digit > largest) {
                largest = digit;
            }
        }
        return largest;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.largestDigit(58321));
    }
}
```

#### JavaScript

```javascript
function largestDigit(n) {
    let magnitude = Math.abs(n);
    let s = String(magnitude);
    let largest = 0;
    for (let i = 0; i < s.length; i += 1) {
        let digit = Number(s[i]);
        if (digit > largest) {
            largest = digit;
        }
    }
    return largest;
}

// Driver code
console.log(JSON.stringify(largestDigit(58321)));
```

#### TypeScript

```typescript
function largestDigit(n: number): number {
    let magnitude: number = Math.abs(n);
    let s: string = String(magnitude);
    let largest: number = 0;
    for (let i = 0; i < s.length; i += 1) {
        let digit: number = Number(s[i]);
        if (digit > largest) {
            largest = digit;
        }
    }
    return largest;
}

// Driver code
console.log(JSON.stringify(largestDigit(58321)));
```

#### Python

```python
def largestDigit(n: int) -> int:
    magnitude: int = abs(n)
    s: str = str(magnitude)
    largest: int = 0
    for i in range(len(s)):
        digit: int = int(s[i])
        if digit > largest:
            largest = digit
    return largest

# Driver code
if __name__ == "__main__":
    print(largestDigit(58321))
```

**Output:**

```text
8
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(d).

## Better Approach

### Approach

The arithmetic scan uses no string.

After each inspection, largest stores the maximum among the digits seen so far. Updating it with the next digit keeps this property true.

### Algorithm

1. Take the absolute value and start largest at 0.
2. Extract the last digit and update largest.
3. Remove that digit using integer division.
4. Return largest after the scan.

### Key Points

Take the absolute value and start largest at 0. Return largest after the scan.

### Dry Run

Input: `largestDigit(58321)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set largest to 0 | `n=58321, largest=0` |
| 2 | Set digit to the remainder of n divided by 10 | `n=58321, largest=0, digit=1` |
| 3 | Set largest to digit | `n=58321, largest=1, digit=1` |
| 4 | Set n to the integer quotient of n divided by 10 | `n=5832, largest=1, digit=1` |
| 5 | Set digit to the remainder of n divided by 10 | `n=5832, largest=1, digit=2` |
| 6 | Set largest to digit | `n=5832, largest=2, digit=2` |
| 7 | Set n to the integer quotient of n divided by 10 | `n=583, largest=2, digit=2` |
| 8 | Set digit to the remainder of n divided by 10 | `n=583, largest=2, digit=3` |
| 9 | Set largest to digit | `n=583, largest=3, digit=3` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `8` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int largestDigit(int n) {
        // Ignore the sign while processing decimal digits.
        n = Math.abs(n);
        int largest = 0;
        while (n > 0) {
            int digit = n % 10;
            if (digit > largest) {
                largest = digit;
            }
            n = n / 10;
        }
        return largest;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.largestDigit(58321));
    }
}
```

#### JavaScript

```javascript
function largestDigit(n) {
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    let largest = 0;
    while (n > 0) {
        let digit = n % 10;
        if (digit > largest) {
            largest = digit;
        }
        n = Math.floor(n / 10);
    }
    return largest;
}

// Driver code
console.log(JSON.stringify(largestDigit(58321)));
```

#### TypeScript

```typescript
function largestDigit(n: number): number {
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    let largest: number = 0;
    while (n > 0) {
        let digit: number = n % 10;
        if (digit > largest) {
            largest = digit;
        }
        n = Math.floor(n / 10);
    }
    return largest;
}

// Driver code
console.log(JSON.stringify(largestDigit(58321)));
```

#### Python

```python
def largestDigit(n: int) -> int:
    # Ignore the sign while processing decimal digits.
    n = abs(n)
    largest: int = 0
    while n > 0:
        digit: int = n % 10
        if digit > largest:
            largest = digit
        n = n // 10
    return largest

# Driver code
if __name__ == "__main__":
    print(largestDigit(58321))
```

**Output:**

```text
8
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(1).

## Optimal Approach

### Approach

Stop immediately at 9 because no larger digit exists. Worst-case complexity is unchanged.

After each inspection, largest stores the maximum among the digits seen so far. Updating it with the next digit keeps this property true.

### Algorithm

1. Use the arithmetic digit scan.
2. Return immediately if largest reaches 9, since no decimal digit can exceed 9.
3. If no 9 appears, finish scanning and return largest.

### Key Points

Use the arithmetic digit scan. If no 9 appears, finish scanning and return largest.

### Dry Run

Input: `largestDigit(58321)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set largest to 0 | `n=58321, largest=0` |
| 2 | Set digit to the remainder of n divided by 10 | `n=58321, largest=0, digit=1` |
| 3 | Set largest to digit | `n=58321, largest=1, digit=1` |
| 4 | Set n to the integer quotient of n divided by 10 | `n=5832, largest=1, digit=1` |
| 5 | Set digit to the remainder of n divided by 10 | `n=5832, largest=1, digit=2` |
| 6 | Set largest to digit | `n=5832, largest=2, digit=2` |
| 7 | Set n to the integer quotient of n divided by 10 | `n=583, largest=2, digit=2` |
| 8 | Set digit to the remainder of n divided by 10 | `n=583, largest=2, digit=3` |
| 9 | Set largest to digit | `n=583, largest=3, digit=3` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `8` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int largestDigit(int n) {
        // Ignore the sign while processing decimal digits.
        n = Math.abs(n);
        int largest = 0;
        while (n > 0) {
            int digit = n % 10;
            if (digit > largest) {
                largest = digit;
            }
            if (largest == 9) {
                return 9;
            }
            n = n / 10;
        }
        return largest;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.largestDigit(58321));
    }
}
```

#### JavaScript

```javascript
function largestDigit(n) {
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    let largest = 0;
    while (n > 0) {
        let digit = n % 10;
        if (digit > largest) {
            largest = digit;
        }
        if (largest == 9) {
            return 9;
        }
        n = Math.floor(n / 10);
    }
    return largest;
}

// Driver code
console.log(JSON.stringify(largestDigit(58321)));
```

#### TypeScript

```typescript
function largestDigit(n: number): number {
    // Ignore the sign while processing decimal digits.
    n = Math.abs(n);
    let largest: number = 0;
    while (n > 0) {
        let digit: number = n % 10;
        if (digit > largest) {
            largest = digit;
        }
        if (largest == 9) {
            return 9;
        }
        n = Math.floor(n / 10);
    }
    return largest;
}

// Driver code
console.log(JSON.stringify(largestDigit(58321)));
```

#### Python

```python
def largestDigit(n: int) -> int:
    # Ignore the sign while processing decimal digits.
    n = abs(n)
    largest: int = 0
    while n > 0:
        digit: int = n % 10
        if digit > largest:
            largest = digit
        if largest == 9:
            return 9
        n = n // 10
    return largest

# Driver code
if __name__ == "__main__":
    print(largestDigit(58321))
```

**Output:**

```text
8
```

### Complexity Analysis

- **Time Complexity:** O(d) worst case.
- **Space Complexity:** O(1).
