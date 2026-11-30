# Count Common Factors

[Open this problem with clickable language tabs](../preview/15-common-factors.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Count positive common factors of a and b. If just one is zero, count divisors of the other magnitude; for (0, 0), return -1.



## Example 1

**Input:** `commonFactors(12, 18)`

**Output:** `4`

**Explanation:** The common positive factors are 1, 2, 3, and 6.

## Example 2

**Input:** `commonFactors(0, 0)`

**Output:** `-1`

**Explanation:** Both numbers are divisible by every positive integer; -1 is the infinite-count sentinel.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

Scan through the smaller magnitude, with signs and zero cases corrected.

The positive common factors of a and b are exactly the positive divisors of their GCD. This lets the optimized methods work on one number instead of checking both repeatedly.

### Algorithm

1. Normalize signs and return -1 if both values are zero.
2. Choose the smaller magnitude as the scan limit, or the nonzero magnitude when one input is zero.
3. Count candidates that divide both inputs exactly.
4. Return the count.

### Key Points

Normalize signs and return -1 if both values are zero. Return the count.

### Dry Run

Input: `commonFactors(12, 18)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set limit to the smaller of a and b | `a=12, b=18, limit=12` |
| 2 | Set count to 0 | `a=12, b=18, limit=12, count=0` |
| 3 | Visit the next value of i: 1 | `a=12, b=18, limit=12, count=0, i=1` |
| 4 | Set dividesA to a % i == 0 | `a=12, b=18, limit=12, count=0, i=1, dividesA=True` |
| 5 | Set dividesB to b % i == 0 | `a=12, b=18, limit=12, count=0, i=1, dividesA=True, dividesB=True` |
| 6 | Set count to count + 1 | `a=12, b=18, limit=12, count=1, i=1, dividesA=True, dividesB=True` |
| 7 | Visit the next value of i: 2 | `a=12, b=18, limit=12, count=1, i=2, dividesA=True, dividesB=True` |
| 8 | Set count to count + 1 | `a=12, b=18, limit=12, count=2, i=2, dividesA=True, dividesB=True` |
| 9 | Visit the next value of i: 3 | `a=12, b=18, limit=12, count=2, i=3, dividesA=True, dividesB=True` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `4` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int commonFactors(int a, int b) {
        a = Math.abs(a);
        b = Math.abs(b);
        if (a == 0 && b == 0) {
            return -1;
        }
        int limit = Math.min(a, b);
        if (limit == 0) {
            limit = Math.max(a, b);
        }
        int count = 0;
        for (int i = 1; i < limit + 1; i += 1) {
            boolean dividesA = a % i == 0;
            boolean dividesB = b % i == 0;
            if (dividesA && dividesB) {
                count = count + 1;
            }
        }
        return count;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.commonFactors(12, 18));
    }
}
```

#### JavaScript

```javascript
function commonFactors(a, b) {
    a = Math.abs(a);
    b = Math.abs(b);
    if (a == 0 && b == 0) {
        return -1;
    }
    let limit = Math.min(a, b);
    if (limit == 0) {
        limit = Math.max(a, b);
    }
    let count = 0;
    for (let i = 1; i < limit + 1; i += 1) {
        let dividesA = a % i == 0;
        let dividesB = b % i == 0;
        if (dividesA && dividesB) {
            count = count + 1;
        }
    }
    return count;
}

// Driver code
console.log(JSON.stringify(commonFactors(12, 18)));
```

#### TypeScript

```typescript
function commonFactors(a: number, b: number): number {
    a = Math.abs(a);
    b = Math.abs(b);
    if (a == 0 && b == 0) {
        return -1;
    }
    let limit: number = Math.min(a, b);
    if (limit == 0) {
        limit = Math.max(a, b);
    }
    let count: number = 0;
    for (let i = 1; i < limit + 1; i += 1) {
        let dividesA: boolean = a % i == 0;
        let dividesB: boolean = b % i == 0;
        if (dividesA && dividesB) {
            count = count + 1;
        }
    }
    return count;
}

// Driver code
console.log(JSON.stringify(commonFactors(12, 18)));
```

#### Python

```python
def commonFactors(a: int, b: int) -> int:
    a = abs(a)
    b = abs(b)
    if a == 0 and b == 0:
        return -1
    limit: int = min(a, b)
    if limit == 0:
        limit = max(a, b)
    count: int = 0
    for i in range(1, limit + 1):
        dividesA: bool = a % i == 0
        dividesB: bool = b % i == 0
        if dividesA and dividesB:
            count = count + 1
    return count

# Driver code
if __name__ == "__main__":
    print(commonFactors(12, 18))
```

**Output:**

```text
4
```

### Complexity Analysis

- **Time Complexity:** O(min(|a|, |b|)) for nonzero inputs; O(max(|a|, |b|)) when one is zero.
- **Space Complexity:** O(1).

## Better Approach

### Approach

All common factors divide gcd(a, b). Compute the gcd, then scan its possible divisors.

The positive common factors of a and b are exactly the positive divisors of their GCD. This lets the optimized methods work on one number instead of checking both repeatedly.

### Algorithm

1. Compute the non-negative gcd using the included helper.
2. Return -1 if the gcd is zero.
3. Scan all positive candidates through the gcd.
4. Count its divisors, which are precisely the common factors.

### Key Points

Compute the non-negative gcd using the included helper. Count its divisors, which are precisely the common factors.

### Dry Run

Input: `commonFactors(12, 18)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set g to the greatest common divisor of a and b | `a=12, b=18, g=6` |
| 2 | Set count to 0 | `a=12, b=18, g=6, count=0` |
| 3 | Visit the next value of i: 1 | `a=12, b=18, g=6, count=0, i=1` |
| 4 | Set count to count + 1 | `a=12, b=18, g=6, count=1, i=1` |
| 5 | Visit the next value of i: 2 | `a=12, b=18, g=6, count=1, i=2` |
| 6 | Set count to count + 1 | `a=12, b=18, g=6, count=2, i=2` |
| 7 | Visit the next value of i: 3 | `a=12, b=18, g=6, count=2, i=3` |
| 8 | Set count to count + 1 | `a=12, b=18, g=6, count=3, i=3` |
| 9 | Visit the next value of i: 4 | `a=12, b=18, g=6, count=3, i=4` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `4` |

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

    public static int commonFactors(int a, int b) {
        int g = gcd(a, b);
        if (g == 0) {
            return -1;
        }
        int count = 0;
        for (int i = 1; i < g + 1; i += 1) {
            if (g % i == 0) {
                count = count + 1;
            }
        }
        return count;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.commonFactors(12, 18));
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

function commonFactors(a, b) {
    let g = gcd(a, b);
    if (g == 0) {
        return -1;
    }
    let count = 0;
    for (let i = 1; i < g + 1; i += 1) {
        if (g % i == 0) {
            count = count + 1;
        }
    }
    return count;
}

// Driver code
console.log(JSON.stringify(commonFactors(12, 18)));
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

function commonFactors(a: number, b: number): number {
    let g: number = gcd(a, b);
    if (g == 0) {
        return -1;
    }
    let count: number = 0;
    for (let i = 1; i < g + 1; i += 1) {
        if (g % i == 0) {
            count = count + 1;
        }
    }
    return count;
}

// Driver code
console.log(JSON.stringify(commonFactors(12, 18)));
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

def commonFactors(a: int, b: int) -> int:
    g: int = gcd(a, b)
    if g == 0:
        return -1
    count: int = 0
    for i in range(1, g + 1):
        if g % i == 0:
            count = count + 1
    return count

# Driver code
if __name__ == "__main__":
    print(commonFactors(12, 18))
```

**Output:**

```text
4
```

### Complexity Analysis

- **Time Complexity:** O(log(min(|a|, |b|) + 1) + g), where g = gcd(a,b); zero inputs handled directly.
- **Space Complexity:** O(1).

## Optimal Approach

### Approach

Compute the gcd and count its divisor pairs through sqrt(g). A square root contributes one factor, not two.

The positive common factors of a and b are exactly the positive divisors of their GCD. This lets the optimized methods work on one number instead of checking both repeatedly.

### Algorithm

1. Compute the gcd and handle the zero-gcd sentinel.
2. Try divisor candidates through its square root.
3. Count two factors for each unequal pair, or one for a square-root pair.
4. Return the total.

### Key Points

Compute the gcd and handle the zero-gcd sentinel. Return the total.

### Dry Run

Input: `commonFactors(12, 18)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set g to the greatest common divisor of a and b | `a=12, b=18, g=6` |
| 2 | Set count to 0 | `a=12, b=18, g=6, count=0` |
| 3 | Set i to 1 | `a=12, b=18, g=6, count=0, i=1` |
| 4 | Set count to count + 1 | `a=12, b=18, g=6, count=1, i=1` |
| 5 | Set pairedDivisor to the integer quotient of g divided by i | `a=12, b=18, g=6, count=1, i=1, pairedDivisor=6` |
| 6 | Set count to count + 1 | `a=12, b=18, g=6, count=2, i=1, pairedDivisor=6` |
| 7 | Set i to i + 1 | `a=12, b=18, g=6, count=2, i=2, pairedDivisor=6` |
| 8 | Set count to count + 1 | `a=12, b=18, g=6, count=3, i=2, pairedDivisor=6` |
| 9 | Set pairedDivisor to the integer quotient of g divided by i | `a=12, b=18, g=6, count=3, i=2, pairedDivisor=3` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `4` |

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

    public static int commonFactors(int a, int b) {
        int g = gcd(a, b);
        if (g == 0) {
            return -1;
        }
        int count = 0;
        int i = 1;
        while (i * i <= g) {
            if (g % i == 0) {
                count = count + 1;
                int pairedDivisor = g / i;
                if (i != pairedDivisor) {
                    count = count + 1;
                }
            }
            i = i + 1;
        }
        return count;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.commonFactors(12, 18));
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

function commonFactors(a, b) {
    let g = gcd(a, b);
    if (g == 0) {
        return -1;
    }
    let count = 0;
    let i = 1;
    while (i * i <= g) {
        if (g % i == 0) {
            count = count + 1;
            let pairedDivisor = Math.floor(g / i);
            if (i != pairedDivisor) {
                count = count + 1;
            }
        }
        i = i + 1;
    }
    return count;
}

// Driver code
console.log(JSON.stringify(commonFactors(12, 18)));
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

function commonFactors(a: number, b: number): number {
    let g: number = gcd(a, b);
    if (g == 0) {
        return -1;
    }
    let count: number = 0;
    let i: number = 1;
    while (i * i <= g) {
        if (g % i == 0) {
            count = count + 1;
            let pairedDivisor: number = Math.floor(g / i);
            if (i != pairedDivisor) {
                count = count + 1;
            }
        }
        i = i + 1;
    }
    return count;
}

// Driver code
console.log(JSON.stringify(commonFactors(12, 18)));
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

def commonFactors(a: int, b: int) -> int:
    g: int = gcd(a, b)
    if g == 0:
        return -1
    count: int = 0
    i: int = 1
    while i * i <= g:
        if g % i == 0:
            count = count + 1
            pairedDivisor: int = g // i
            if i != pairedDivisor:
                count = count + 1
        i = i + 1
    return count

# Driver code
if __name__ == "__main__":
    print(commonFactors(12, 18))
```

**Output:**

```text
4
```

### Complexity Analysis

- **Time Complexity:** O(log(min(|a|, |b|) + 1) + √g); zero inputs handled directly.
- **Space Complexity:** O(1).
