# GCD of Two Numbers

[Open this problem with clickable language tabs](../preview/11-gcd-of-two-numbers.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Return the non-negative greatest common divisor. Use gcd(0, b) = |b| and the programming convention gcd(0, 0) = 0.

**Problem links:** [LeetCode](https://leetcode.com/problems/find-greatest-common-divisor-of-array/) · [GFG](https://www.geeksforgeeks.org/problems/gcd-of-two-numbers3459/1)

## Example 1

**Input:** `gcd(12, 18)`

**Output:** `6`

**Explanation:** The common divisors are 1, 2, 3, and 6; the largest is 6.

## Example 2

**Input:** `gcd(0, 5)`

**Output:** `5`

**Explanation:** Every positive integer divides zero, so gcd(0, 5) is 5.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

The factor scan, corrected for signs and zeros.

A number divides both a and b exactly when it divides both b and a % b. Euclid’s method keeps the common divisors unchanged while shrinking the values.

### Algorithm

1. Normalize both signs.
2. If either value is zero, return the other magnitude.
3. Scan from 1 through the smaller magnitude.
4. Remember each common divisor; the last match is the greatest.

### Key Points

Normalize both signs. Remember each common divisor; the last match is the greatest.

### Dry Run

Input: `gcd(12, 18)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set answer to 1 | `a=12, b=18, answer=1` |
| 2 | Visit the next value of i: 1 | `a=12, b=18, answer=1, i=1` |
| 3 | Set dividesA to a % i == 0 | `a=12, b=18, answer=1, i=1, dividesA=True` |
| 4 | Set dividesB to b % i == 0 | `a=12, b=18, answer=1, i=1, dividesA=True, dividesB=True` |
| 5 | Visit the next value of i: 2 | `a=12, b=18, answer=1, i=2, dividesA=True, dividesB=True` |
| 6 | Set answer to i | `a=12, b=18, answer=2, i=2, dividesA=True, dividesB=True` |
| 7 | Visit the next value of i: 3 | `a=12, b=18, answer=2, i=3, dividesA=True, dividesB=True` |
| 8 | Set answer to i | `a=12, b=18, answer=3, i=3, dividesA=True, dividesB=True` |
| 9 | Visit the next value of i: 4 | `a=12, b=18, answer=3, i=4, dividesA=True, dividesB=True` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `6` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int gcd(int a, int b) {
        a = Math.abs(a);
        b = Math.abs(b);
        if (a == 0) {
            return b;
        }
        if (b == 0) {
            return a;
        }
        int answer = 1;
        for (int i = 1; i < Math.min(a, b) + 1; i += 1) {
            boolean dividesA = a % i == 0;
            boolean dividesB = b % i == 0;
            if (dividesA && dividesB) {
                answer = i;
            }
        }
        return answer;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.gcd(12, 18));
    }
}
```

#### JavaScript

```javascript
function gcd(a, b) {
    a = Math.abs(a);
    b = Math.abs(b);
    if (a == 0) {
        return b;
    }
    if (b == 0) {
        return a;
    }
    let answer = 1;
    for (let i = 1; i < Math.min(a, b) + 1; i += 1) {
        let dividesA = a % i == 0;
        let dividesB = b % i == 0;
        if (dividesA && dividesB) {
            answer = i;
        }
    }
    return answer;
}

// Driver code
console.log(JSON.stringify(gcd(12, 18)));
```

#### TypeScript

```typescript
function gcd(a: number, b: number): number {
    a = Math.abs(a);
    b = Math.abs(b);
    if (a == 0) {
        return b;
    }
    if (b == 0) {
        return a;
    }
    let answer: number = 1;
    for (let i = 1; i < Math.min(a, b) + 1; i += 1) {
        let dividesA: boolean = a % i == 0;
        let dividesB: boolean = b % i == 0;
        if (dividesA && dividesB) {
            answer = i;
        }
    }
    return answer;
}

// Driver code
console.log(JSON.stringify(gcd(12, 18)));
```

#### Python

```python
def gcd(a: int, b: int) -> int:
    a = abs(a)
    b = abs(b)
    if a == 0:
        return b
    if b == 0:
        return a
    answer: int = 1
    for i in range(1, min(a, b) + 1):
        dividesA: bool = a % i == 0
        dividesB: bool = b % i == 0
        if dividesA and dividesB:
            answer = i
    return answer

# Driver code
if __name__ == "__main__":
    print(gcd(12, 18))
```

**Output:**

```text
6
```

### Complexity Analysis

- **Time Complexity:** O(min(|a|, |b|)) for nonzero inputs.
- **Space Complexity:** O(1).

## Better Approach

### Approach

Scan downwards from the smaller magnitude and return the first common divisor. It may stop sooner but has the same worst-case bound.

A number divides both a and b exactly when it divides both b and a % b. Euclid’s method keeps the common divisors unchanged while shrinking the values.

### Algorithm

1. Normalize signs and handle zeros.
2. Start at the smaller magnitude and scan downwards.
3. Return the first candidate that divides both inputs.

### Key Points

Normalize signs and handle zeros. Return the first candidate that divides both inputs.

### Dry Run

Input: `gcd(12, 18)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Visit the next value of i: 12 | `a=12, b=18, i=12` |
| 2 | Set dividesA to a % i == 0 | `a=12, b=18, i=12, dividesA=True` |
| 3 | Set dividesB to b % i == 0 | `a=12, b=18, i=12, dividesA=True, dividesB=False` |
| 4 | Visit the next value of i: 11 | `a=12, b=18, i=11, dividesA=True, dividesB=False` |
| 5 | Set dividesA to a % i == 0 | `a=12, b=18, i=11, dividesA=False, dividesB=False` |
| 6 | Visit the next value of i: 10 | `a=12, b=18, i=10, dividesA=False, dividesB=False` |
| 7 | Visit the next value of i: 9 | `a=12, b=18, i=9, dividesA=False, dividesB=False` |
| 8 | Set dividesB to b % i == 0 | `a=12, b=18, i=9, dividesA=False, dividesB=True` |
| 9 | Visit the next value of i: 8 | `a=12, b=18, i=8, dividesA=False, dividesB=True` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `6` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int gcd(int a, int b) {
        a = Math.abs(a);
        b = Math.abs(b);
        if (a == 0) {
            return b;
        }
        if (b == 0) {
            return a;
        }
        for (int i = Math.min(a, b); i > 0; i += -1) {
            boolean dividesA = a % i == 0;
            boolean dividesB = b % i == 0;
            if (dividesA && dividesB) {
                return i;
            }
        }
        return 1;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.gcd(12, 18));
    }
}
```

#### JavaScript

```javascript
function gcd(a, b) {
    a = Math.abs(a);
    b = Math.abs(b);
    if (a == 0) {
        return b;
    }
    if (b == 0) {
        return a;
    }
    for (let i = Math.min(a, b); i > 0; i += -1) {
        let dividesA = a % i == 0;
        let dividesB = b % i == 0;
        if (dividesA && dividesB) {
            return i;
        }
    }
    return 1;
}

// Driver code
console.log(JSON.stringify(gcd(12, 18)));
```

#### TypeScript

```typescript
function gcd(a: number, b: number): number {
    a = Math.abs(a);
    b = Math.abs(b);
    if (a == 0) {
        return b;
    }
    if (b == 0) {
        return a;
    }
    for (let i = Math.min(a, b); i > 0; i += -1) {
        let dividesA: boolean = a % i == 0;
        let dividesB: boolean = b % i == 0;
        if (dividesA && dividesB) {
            return i;
        }
    }
    return 1;
}

// Driver code
console.log(JSON.stringify(gcd(12, 18)));
```

#### Python

```python
def gcd(a: int, b: int) -> int:
    a = abs(a)
    b = abs(b)
    if a == 0:
        return b
    if b == 0:
        return a
    for i in range(min(a, b), 0, -1):
        dividesA: bool = a % i == 0
        dividesB: bool = b % i == 0
        if dividesA and dividesB:
            return i
    return 1

# Driver code
if __name__ == "__main__":
    print(gcd(12, 18))
```

**Output:**

```text
6
```

### Complexity Analysis

- **Time Complexity:** O(min(|a|, |b|)) for nonzero inputs.
- **Space Complexity:** O(1).

## Optimal Approach

### Approach

Euclid: replace (a, b) with (b, a % b) until the remainder is zero. Remainders skip repeated subtraction.

A number divides both a and b exactly when it divides both b and a % b. Euclid’s method keeps the common divisors unchanged while shrinking the values.

### Algorithm

1. Normalize both signs.
2. While b is nonzero, compute a % b.
3. Replace a with b and b with the remainder.
4. Return a when b becomes zero.

### Key Points

Normalize both signs. Return a when b becomes zero.

### Dry Run

Input: `gcd(12, 18)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set remainder to the remainder of a divided by b | `a=12, b=18, remainder=12` |
| 2 | Set a to b | `a=18, b=18, remainder=12` |
| 3 | Set b to remainder | `a=18, b=12, remainder=12` |
| 4 | Set remainder to the remainder of a divided by b | `a=18, b=12, remainder=6` |
| 5 | Set a to b | `a=12, b=12, remainder=6` |
| 6 | Set b to remainder | `a=12, b=6, remainder=6` |
| 7 | Set remainder to the remainder of a divided by b | `a=12, b=6, remainder=0` |
| 8 | Set a to b | `a=6, b=6, remainder=0` |
| 9 | Set b to remainder | `a=6, b=0, remainder=0` |
| Result | Return | `6` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int gcd(int a, int b) {
        a = Math.abs(a);
        b = Math.abs(b);
        while (b != 0) {
            int remainder = a % b;
            a = b;
            b = remainder;
        }
        return a;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.gcd(12, 18));
    }
}
```

#### JavaScript

```javascript
function gcd(a, b) {
    a = Math.abs(a);
    b = Math.abs(b);
    while (b != 0) {
        let remainder = a % b;
        a = b;
        b = remainder;
    }
    return a;
}

// Driver code
console.log(JSON.stringify(gcd(12, 18)));
```

#### TypeScript

```typescript
function gcd(a: number, b: number): number {
    a = Math.abs(a);
    b = Math.abs(b);
    while (b != 0) {
        let remainder: number = a % b;
        a = b;
        b = remainder;
    }
    return a;
}

// Driver code
console.log(JSON.stringify(gcd(12, 18)));
```

#### Python

```python
def gcd(a: int, b: int) -> int:
    a = abs(a)
    b = abs(b)
    while b != 0:
        # Use the remainder to reduce the GCD problem.
        remainder: int = a % b
        a = b
        b = remainder
    return a

# Driver code
if __name__ == "__main__":
    print(gcd(12, 18))
```

**Output:**

```text
6
```

### Complexity Analysis

- **Time Complexity:** O(log(min(|a|, |b|) + 1)) for nonzero inputs; O(1) for a zero input.
- **Space Complexity:** O(1).
