# Check for Prime Number

[Open this problem with clickable language tabs](../preview/09-prime-number.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Return whether n has exactly two positive divisors. Values <= 1 are not prime.

**Problem links:** [GFG](https://www.geeksforgeeks.org/problems/prime-number2314/1)

## Example 1

**Input:** `isPrime(7)`

**Output:** `true`

**Explanation:** The only positive divisors of 7 are 1 and 7.

## Example 2

**Input:** `isPrime(49)`

**Output:** `false`

**Explanation:** 49 = 7 × 7, so it has a divisor other than 1 and itself.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

Try all possible divisors between 2 and n - 1.

If n has a factor larger than its square root, the paired factor must be smaller than the square root. A completed square-root scan therefore rules out every composite factor pair.

### Algorithm

1. Reject values at most 1.
2. Try every divisor from 2 through n - 1.
3. Return false as soon as a divisor is found.
4. Return true if the entire scan finishes.

### Key Points

Reject values at most 1. Return true if the entire scan finishes.

### Dry Run

Input: `isPrime(7)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Visit the next value of i: 2 | `n=7, i=2` |
| 2 | Visit the next value of i: 3 | `n=7, i=3` |
| 3 | Visit the next value of i: 4 | `n=7, i=4` |
| 4 | Visit the next value of i: 5 | `n=7, i=5` |
| 5 | Visit the next value of i: 6 | `n=7, i=6` |
| Result | Return | `true` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static boolean isPrime(int n) {
        if (n <= 1) {
            return false;
        }
        for (int i = 2; i < n; i += 1) {
            if (n % i == 0) {
                return false;
            }
        }
        return true;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.isPrime(7));
    }
}
```

#### JavaScript

```javascript
function isPrime(n) {
    if (n <= 1) {
        return false;
    }
    for (let i = 2; i < n; i += 1) {
        if (n % i == 0) {
            return false;
        }
    }
    return true;
}

// Driver code
console.log(JSON.stringify(isPrime(7)));
```

#### TypeScript

```typescript
function isPrime(n: number): boolean {
    if (n <= 1) {
        return false;
    }
    for (let i = 2; i < n; i += 1) {
        if (n % i == 0) {
            return false;
        }
    }
    return true;
}

// Driver code
console.log(JSON.stringify(isPrime(7)));
```

#### Python

```python
def isPrime(n: int) -> bool:
    if n <= 1:
        return False
    for i in range(2, n):
        if n % i == 0:
            return False
    return True

# Driver code
if __name__ == "__main__":
    print(isPrime(7))
```

**Output:**

```text
true
```

### Complexity Analysis

- **Time Complexity:** O(n).
- **Space Complexity:** O(1).

## Better Approach

### Approach

If a factor exists, one member of its pair is at most sqrt(n).

If n has a factor larger than its square root, the paired factor must be smaller than the square root. A completed square-root scan therefore rules out every composite factor pair.

### Algorithm

1. Reject values at most 1.
2. Test candidates i while i * i <= n.
3. Return false if any candidate divides n, otherwise return true.

### Key Points

Reject values at most 1. Return false if any candidate divides n, otherwise return true.

### Dry Run

Input: `isPrime(7)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set i to 2 | `n=7, i=2` |
| 2 | Set i to i + 1 | `n=7, i=3` |
| Result | Return | `true` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static boolean isPrime(int n) {
        if (n <= 1) {
            return false;
        }
        int i = 2;
        while (i * i <= n) {
            if (n % i == 0) {
                return false;
            }
            i = i + 1;
        }
        return true;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.isPrime(7));
    }
}
```

#### JavaScript

```javascript
function isPrime(n) {
    if (n <= 1) {
        return false;
    }
    let i = 2;
    while (i * i <= n) {
        if (n % i == 0) {
            return false;
        }
        i = i + 1;
    }
    return true;
}

// Driver code
console.log(JSON.stringify(isPrime(7)));
```

#### TypeScript

```typescript
function isPrime(n: number): boolean {
    if (n <= 1) {
        return false;
    }
    let i: number = 2;
    while (i * i <= n) {
        if (n % i == 0) {
            return false;
        }
        i = i + 1;
    }
    return true;
}

// Driver code
console.log(JSON.stringify(isPrime(7)));
```

#### Python

```python
def isPrime(n: int) -> bool:
    if n <= 1:
        return False
    i: int = 2
    while i * i <= n:
        if n % i == 0:
            return False
        i = i + 1
    return True

# Driver code
if __name__ == "__main__":
    print(isPrime(7))
```

**Output:**

```text
true
```

### Complexity Analysis

- **Time Complexity:** O(√n).
- **Space Complexity:** O(1).

## Optimal Approach

### Approach

Handle 2 separately, reject other evens, then test only odd candidates. This improves the constant factor, not the asymptotic bound. Optimal here means the best elementary trial-division variant, not the fastest possible primality algorithm.

If n has a factor larger than its square root, the paired factor must be smaller than the square root. A completed square-root scan therefore rules out every composite factor pair.

### Algorithm

1. Reject values at most 1; accept 2.
2. Reject every other even number.
3. Test only odd candidates from 3 through the square root.
4. Return false on a divisor, or true when the scan finishes.

### Key Points

Reject values at most 1; accept 2. Return false on a divisor, or true when the scan finishes.

### Dry Run

Input: `isPrime(7)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set i to 3 | `n=7, i=3` |
| Result | Return | `true` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static boolean isPrime(int n) {
        if (n <= 1) {
            return false;
        }
        if (n == 2) {
            return true;
        }
        if (n % 2 == 0) {
            return false;
        }
        int i = 3;
        while (i * i <= n) {
            if (n % i == 0) {
                return false;
            }
            i = i + 2;
        }
        return true;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.isPrime(7));
    }
}
```

#### JavaScript

```javascript
function isPrime(n) {
    if (n <= 1) {
        return false;
    }
    if (n == 2) {
        return true;
    }
    if (n % 2 == 0) {
        return false;
    }
    let i = 3;
    while (i * i <= n) {
        if (n % i == 0) {
            return false;
        }
        i = i + 2;
    }
    return true;
}

// Driver code
console.log(JSON.stringify(isPrime(7)));
```

#### TypeScript

```typescript
function isPrime(n: number): boolean {
    if (n <= 1) {
        return false;
    }
    if (n == 2) {
        return true;
    }
    if (n % 2 == 0) {
        return false;
    }
    let i: number = 3;
    while (i * i <= n) {
        if (n % i == 0) {
            return false;
        }
        i = i + 2;
    }
    return true;
}

// Driver code
console.log(JSON.stringify(isPrime(7)));
```

#### Python

```python
def isPrime(n: int) -> bool:
    if n <= 1:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False
    i: int = 3
    while i * i <= n:
        if n % i == 0:
            return False
        i = i + 2
    return True

# Driver code
if __name__ == "__main__":
    print(isPrime(7))
```

**Output:**

```text
true
```

### Complexity Analysis

- **Time Complexity:** O(√n).
- **Space Complexity:** O(1).
