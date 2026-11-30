# LCM of Two Numbers

[Open this problem with clickable language tabs](../preview/12-lcm-of-two-numbers.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Return the non-negative least common multiple; return 0 if either input is zero. For shared int examples, require |a × b| <= 2,147,483,647.

**Problem links:** [LeetCode](https://leetcode.com/problems/number-of-subarrays-with-lcm-equal-to-k/) · [GFG](https://www.geeksforgeeks.org/problems/lcm-of-two-numbers/1)

## Example 1

**Input:** `lcm(4, 6)`

**Output:** `12`

**Explanation:** 12 is the smallest positive integer divisible by both 4 and 6.

## Example 2

**Input:** `lcm(-4, 6)`

**Output:** `12`

**Explanation:** The LCM uses magnitudes, so the result is still 12.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

Try every integer starting at the larger magnitude until both numbers divide it.

A common multiple must be a multiple of the larger input. The GCD formula removes the factors shared by both numbers so that they are not counted twice in the product.

### Algorithm

1. Normalize signs; return 0 if either value is zero.
2. Start at the larger input magnitude.
3. Increase the candidate by 1 until both numbers divide it.
4. Return the first matching candidate.

### Key Points

Normalize signs; return 0 if either value is zero. Return the first matching candidate.

### Dry Run

Input: `lcm(4, 6)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set candidate to the larger of a and b | `a=4, b=6, candidate=6` |
| 2 | Set candidate to candidate + 1 | `a=4, b=6, candidate=7` |
| 3 | Set candidate to candidate + 1 | `a=4, b=6, candidate=8` |
| 4 | Set candidate to candidate + 1 | `a=4, b=6, candidate=9` |
| 5 | Set candidate to candidate + 1 | `a=4, b=6, candidate=10` |
| 6 | Set candidate to candidate + 1 | `a=4, b=6, candidate=11` |
| 7 | Set candidate to candidate + 1 | `a=4, b=6, candidate=12` |
| Result | Return | `12` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int lcm(int a, int b) {
        a = Math.abs(a);
        b = Math.abs(b);
        if (a == 0 || b == 0) {
            return 0;
        }
        int candidate = Math.max(a, b);
        while (candidate % a != 0 || candidate % b != 0) {
            candidate = candidate + 1;
        }
        return candidate;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.lcm(4, 6));
    }
}
```

#### JavaScript

```javascript
function lcm(a, b) {
    a = Math.abs(a);
    b = Math.abs(b);
    if (a == 0 || b == 0) {
        return 0;
    }
    let candidate = Math.max(a, b);
    while (candidate % a != 0 || candidate % b != 0) {
        candidate = candidate + 1;
    }
    return candidate;
}

// Driver code
console.log(JSON.stringify(lcm(4, 6)));
```

#### TypeScript

```typescript
function lcm(a: number, b: number): number {
    a = Math.abs(a);
    b = Math.abs(b);
    if (a == 0 || b == 0) {
        return 0;
    }
    let candidate: number = Math.max(a, b);
    while (candidate % a != 0 || candidate % b != 0) {
        candidate = candidate + 1;
    }
    return candidate;
}

// Driver code
console.log(JSON.stringify(lcm(4, 6)));
```

#### Python

```python
def lcm(a: int, b: int) -> int:
    a = abs(a)
    b = abs(b)
    if a == 0 or b == 0:
        return 0
    candidate: int = max(a, b)
    while candidate % a != 0 or candidate % b != 0:
        candidate = candidate + 1
    return candidate

# Driver code
if __name__ == "__main__":
    print(lcm(4, 6))
```

**Output:**

```text
12
```

### Complexity Analysis

- **Time Complexity:** O(|a × b|) upper bound.
- **Space Complexity:** O(1).

## Better Approach

### Approach

Check only multiples of the larger magnitude.

A common multiple must be a multiple of the larger input. The GCD formula removes the factors shared by both numbers so that they are not counted twice in the product.

### Algorithm

1. Normalize signs and handle zero.
2. Generate successive multiples of the larger magnitude.
3. Return the first multiple divisible by the smaller magnitude.

### Key Points

Normalize signs and handle zero. Return the first multiple divisible by the smaller magnitude.

### Dry Run

Input: `lcm(4, 6)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set high to the larger of a and b | `a=4, b=6, high=6` |
| 2 | Set low to the smaller of a and b | `a=4, b=6, high=6, low=4` |
| 3 | Visit the next value of i: 1 | `a=4, b=6, high=6, low=4, i=1` |
| 4 | Set candidate to high * i | `a=4, b=6, high=6, low=4, i=1, candidate=6` |
| 5 | Visit the next value of i: 2 | `a=4, b=6, high=6, low=4, i=2, candidate=6` |
| 6 | Set candidate to high * i | `a=4, b=6, high=6, low=4, i=2, candidate=12` |
| Result | Return | `12` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int lcm(int a, int b) {
        a = Math.abs(a);
        b = Math.abs(b);
        if (a == 0 || b == 0) {
            return 0;
        }
        int high = Math.max(a, b);
        int low = Math.min(a, b);
        for (int i = 1; i < low + 1; i += 1) {
            int candidate = high * i;
            if (candidate % low == 0) {
                return candidate;
            }
        }
        return high * low;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.lcm(4, 6));
    }
}
```

#### JavaScript

```javascript
function lcm(a, b) {
    a = Math.abs(a);
    b = Math.abs(b);
    if (a == 0 || b == 0) {
        return 0;
    }
    let high = Math.max(a, b);
    let low = Math.min(a, b);
    for (let i = 1; i < low + 1; i += 1) {
        let candidate = high * i;
        if (candidate % low == 0) {
            return candidate;
        }
    }
    return high * low;
}

// Driver code
console.log(JSON.stringify(lcm(4, 6)));
```

#### TypeScript

```typescript
function lcm(a: number, b: number): number {
    a = Math.abs(a);
    b = Math.abs(b);
    if (a == 0 || b == 0) {
        return 0;
    }
    let high: number = Math.max(a, b);
    let low: number = Math.min(a, b);
    for (let i = 1; i < low + 1; i += 1) {
        let candidate: number = high * i;
        if (candidate % low == 0) {
            return candidate;
        }
    }
    return high * low;
}

// Driver code
console.log(JSON.stringify(lcm(4, 6)));
```

#### Python

```python
def lcm(a: int, b: int) -> int:
    a = abs(a)
    b = abs(b)
    if a == 0 or b == 0:
        return 0
    high: int = max(a, b)
    low: int = min(a, b)
    for i in range(1, low + 1):
        candidate: int = high * i
        if candidate % low == 0:
            return candidate
    return high * low

# Driver code
if __name__ == "__main__":
    print(lcm(4, 6))
```

**Output:**

```text
12
```

### Complexity Analysis

- **Time Complexity:** O(min(|a|, |b|)) worst case.
- **Space Complexity:** O(1).

## Optimal Approach

### Approach

Use lcm(a, b) = |a| / gcd(a, b) × |b|. Divide before multiplying. The full gcd helper is included.

A common multiple must be a multiple of the larger input. The GCD formula removes the factors shared by both numbers so that they are not counted twice in the product.

### Algorithm

1. Normalize signs and handle zero.
2. Compute gcd(a, b) with the included Euclidean helper.
3. Divide a by the gcd before multiplying by b.
4. Return the resulting non-negative LCM.

### Key Points

Normalize signs and handle zero. Return the resulting non-negative LCM.

### Dry Run

Input: `lcm(4, 6)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set commonDivisor to the greatest common divisor of a and b | `a=4, b=6, commonDivisor=2` |
| 2 | Set reducedA to the integer quotient of a divided by commonDivisor | `a=4, b=6, commonDivisor=2, reducedA=2` |
| 3 | Set result to reducedA * b | `a=4, b=6, commonDivisor=2, reducedA=2, result=12` |
| Result | Return | `12` |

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

    public static int lcm(int a, int b) {
        a = Math.abs(a);
        b = Math.abs(b);
        if (a == 0 || b == 0) {
            return 0;
        }
        int commonDivisor = gcd(a, b);
        int reducedA = a / commonDivisor;
        int result = reducedA * b;
        return result;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.lcm(4, 6));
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

function lcm(a, b) {
    a = Math.abs(a);
    b = Math.abs(b);
    if (a == 0 || b == 0) {
        return 0;
    }
    let commonDivisor = gcd(a, b);
    let reducedA = Math.floor(a / commonDivisor);
    let result = reducedA * b;
    return result;
}

// Driver code
console.log(JSON.stringify(lcm(4, 6)));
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

function lcm(a: number, b: number): number {
    a = Math.abs(a);
    b = Math.abs(b);
    if (a == 0 || b == 0) {
        return 0;
    }
    let commonDivisor: number = gcd(a, b);
    let reducedA: number = Math.floor(a / commonDivisor);
    let result: number = reducedA * b;
    return result;
}

// Driver code
console.log(JSON.stringify(lcm(4, 6)));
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

def lcm(a: int, b: int) -> int:
    a = abs(a)
    b = abs(b)
    if a == 0 or b == 0:
        return 0
    commonDivisor: int = gcd(a, b)
    reducedA: int = a // commonDivisor
    result: int = reducedA * b
    return result

# Driver code
if __name__ == "__main__":
    print(lcm(4, 6))
```

**Output:**

```text
12
```

### Complexity Analysis

- **Time Complexity:** O(log(min(|a|, |b|) + 1)) for nonzero inputs; O(1) for a zero input.
- **Space Complexity:** O(1).
