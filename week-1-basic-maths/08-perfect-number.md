# Check for Perfect Number

[Open this problem with clickable language tabs](../preview/08-perfect-number.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Return whether a positive integer equals the sum of its proper positive divisors. Values <= 1 return false.

**Problem links:** [LeetCode](https://leetcode.com/problems/perfect-number/) · [GFG](https://www.geeksforgeeks.org/problems/perfect-numbers3207/1)

## Example 1

**Input:** `isPerfectNumber(28)`

**Output:** `true`

**Explanation:** The proper divisors 1, 2, 4, 7, and 14 sum to 28.

## Example 2

**Input:** `isPerfectNumber(12)`

**Output:** `false`

**Explanation:** The proper divisors 1, 2, 3, 4, and 6 sum to 16.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

Try every possible proper divisor from 1 through n - 1.

Proper divisors exclude the number itself. Whenever i divides n, n / i is also a divisor; this pairing is what makes the square-root method possible.

### Algorithm

1. Return false for inputs at most 1.
2. Try every candidate from 1 to n - 1.
3. Add each candidate that divides n exactly.
4. Compare the total with n.

### Key Points

Return false for inputs at most 1. Compare the total with n.

### Dry Run

Input: `isPerfectNumber(28)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set total to 0 | `n=28, total=0` |
| 2 | Visit the next value of i: 1 | `n=28, total=0, i=1` |
| 3 | Set total to total + i | `n=28, total=1, i=1` |
| 4 | Visit the next value of i: 2 | `n=28, total=1, i=2` |
| 5 | Set total to total + i | `n=28, total=3, i=2` |
| 6 | Visit the next value of i: 3 | `n=28, total=3, i=3` |
| 7 | Visit the next value of i: 4 | `n=28, total=3, i=4` |
| 8 | Set total to total + i | `n=28, total=7, i=4` |
| 9 | Visit the next value of i: 5 | `n=28, total=7, i=5` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `true` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static boolean isPerfectNumber(int n) {
        if (n <= 1) {
            return false;
        }
        int total = 0;
        for (int i = 1; i < n; i += 1) {
            if (n % i == 0) {
                total = total + i;
            }
        }
        return total == n;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.isPerfectNumber(28));
    }
}
```

#### JavaScript

```javascript
function isPerfectNumber(n) {
    if (n <= 1) {
        return false;
    }
    let total = 0;
    for (let i = 1; i < n; i += 1) {
        if (n % i == 0) {
            total = total + i;
        }
    }
    return total == n;
}

// Driver code
console.log(JSON.stringify(isPerfectNumber(28)));
```

#### TypeScript

```typescript
function isPerfectNumber(n: number): boolean {
    if (n <= 1) {
        return false;
    }
    let total: number = 0;
    for (let i = 1; i < n; i += 1) {
        if (n % i == 0) {
            total = total + i;
        }
    }
    return total == n;
}

// Driver code
console.log(JSON.stringify(isPerfectNumber(28)));
```

#### Python

```python
def isPerfectNumber(n: int) -> bool:
    if n <= 1:
        return False
    total: int = 0
    for i in range(1, n):
        if n % i == 0:
            total = total + i
    return total == n

# Driver code
if __name__ == "__main__":
    print(isPerfectNumber(28))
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

No proper divisor can exceed n / 2. Halve the search range; the Big-O stays the same.

Proper divisors exclude the number itself. Whenever i divides n, n / i is also a divisor; this pairing is what makes the square-root method possible.

### Algorithm

1. Return false for inputs at most 1.
2. Try candidates only through n / 2.
3. Add the exact divisors and compare the total with n.

### Key Points

Return false for inputs at most 1. Add the exact divisors and compare the total with n.

### Dry Run

Input: `isPerfectNumber(28)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set total to 0 | `n=28, total=0` |
| 2 | Visit the next value of i: 1 | `n=28, total=0, i=1` |
| 3 | Set total to total + i | `n=28, total=1, i=1` |
| 4 | Visit the next value of i: 2 | `n=28, total=1, i=2` |
| 5 | Set total to total + i | `n=28, total=3, i=2` |
| 6 | Visit the next value of i: 3 | `n=28, total=3, i=3` |
| 7 | Visit the next value of i: 4 | `n=28, total=3, i=4` |
| 8 | Set total to total + i | `n=28, total=7, i=4` |
| 9 | Visit the next value of i: 5 | `n=28, total=7, i=5` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `true` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static boolean isPerfectNumber(int n) {
        if (n <= 1) {
            return false;
        }
        int total = 0;
        for (int i = 1; i < n / 2 + 1; i += 1) {
            if (n % i == 0) {
                total = total + i;
            }
        }
        return total == n;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.isPerfectNumber(28));
    }
}
```

#### JavaScript

```javascript
function isPerfectNumber(n) {
    if (n <= 1) {
        return false;
    }
    let total = 0;
    for (let i = 1; i < Math.floor(n / 2) + 1; i += 1) {
        if (n % i == 0) {
            total = total + i;
        }
    }
    return total == n;
}

// Driver code
console.log(JSON.stringify(isPerfectNumber(28)));
```

#### TypeScript

```typescript
function isPerfectNumber(n: number): boolean {
    if (n <= 1) {
        return false;
    }
    let total: number = 0;
    for (let i = 1; i < Math.floor(n / 2) + 1; i += 1) {
        if (n % i == 0) {
            total = total + i;
        }
    }
    return total == n;
}

// Driver code
console.log(JSON.stringify(isPerfectNumber(28)));
```

#### Python

```python
def isPerfectNumber(n: int) -> bool:
    if n <= 1:
        return False
    total: int = 0
    for i in range(1, n // 2 + 1):
        if n % i == 0:
            total = total + i
    return total == n

# Driver code
if __name__ == "__main__":
    print(isPerfectNumber(28))
```

**Output:**

```text
true
```

### Complexity Analysis

- **Time Complexity:** O(n).
- **Space Complexity:** O(1).

## Optimal Approach

### Approach

Add divisor pairs i and n / i through sqrt(n); add a square-root divisor only once and exclude n.

Proper divisors exclude the number itself. Whenever i divides n, n / i is also a divisor; this pairing is what makes the square-root method possible.

### Algorithm

1. Return false for inputs at most 1 and start the sum at 1.
2. Try candidates i from 2 while i * i <= n.
3. When i divides n, add i and its partner n / i.
4. Add a square-root factor only once.
5. Compare the total with n.

### Key Points

Return false for inputs at most 1 and start the sum at 1. Compare the total with n.

### Dry Run

Input: `isPerfectNumber(28)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set total to 1 | `n=28, total=1` |
| 2 | Set i to 2 | `n=28, total=1, i=2` |
| 3 | Set total to total + i | `n=28, total=3, i=2` |
| 4 | Set pairedDivisor to the integer quotient of n divided by i | `n=28, total=3, i=2, pairedDivisor=14` |
| 5 | Set total to total + pairedDivisor | `n=28, total=17, i=2, pairedDivisor=14` |
| 6 | Set i to i + 1 | `n=28, total=17, i=3, pairedDivisor=14` |
| 7 | Set i to i + 1 | `n=28, total=17, i=4, pairedDivisor=14` |
| 8 | Set total to total + i | `n=28, total=21, i=4, pairedDivisor=14` |
| 9 | Set pairedDivisor to the integer quotient of n divided by i | `n=28, total=21, i=4, pairedDivisor=7` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `true` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static boolean isPerfectNumber(int n) {
        if (n <= 1) {
            return false;
        }
        int total = 1;
        int i = 2;
        while (i * i <= n) {
            if (n % i == 0) {
                total = total + i;
                int pairedDivisor = n / i;
                if (i != pairedDivisor) {
                    total = total + pairedDivisor;
                }
            }
            i = i + 1;
        }
        return total == n;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.isPerfectNumber(28));
    }
}
```

#### JavaScript

```javascript
function isPerfectNumber(n) {
    if (n <= 1) {
        return false;
    }
    let total = 1;
    let i = 2;
    while (i * i <= n) {
        if (n % i == 0) {
            total = total + i;
            let pairedDivisor = Math.floor(n / i);
            if (i != pairedDivisor) {
                total = total + pairedDivisor;
            }
        }
        i = i + 1;
    }
    return total == n;
}

// Driver code
console.log(JSON.stringify(isPerfectNumber(28)));
```

#### TypeScript

```typescript
function isPerfectNumber(n: number): boolean {
    if (n <= 1) {
        return false;
    }
    let total: number = 1;
    let i: number = 2;
    while (i * i <= n) {
        if (n % i == 0) {
            total = total + i;
            let pairedDivisor: number = Math.floor(n / i);
            if (i != pairedDivisor) {
                total = total + pairedDivisor;
            }
        }
        i = i + 1;
    }
    return total == n;
}

// Driver code
console.log(JSON.stringify(isPerfectNumber(28)));
```

#### Python

```python
def isPerfectNumber(n: int) -> bool:
    if n <= 1:
        return False
    total: int = 1
    i: int = 2
    while i * i <= n:
        if n % i == 0:
            total = total + i
            pairedDivisor: int = n // i
            if i != pairedDivisor:
                total = total + pairedDivisor
        i = i + 1
    return total == n

# Driver code
if __name__ == "__main__":
    print(isPerfectNumber(28))
```

**Output:**

```text
true
```

### Complexity Analysis

- **Time Complexity:** O(√n).
- **Space Complexity:** O(1).
