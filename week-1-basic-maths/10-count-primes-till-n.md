# Count of Prime Numbers till N

[Open this problem with clickable language tabs](../preview/10-count-primes-till-n.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Count primes in [2, n], including n. This differs from the linked LeetCode variant, which excludes n. Values < 2 return 0.

**Problem links:** [LeetCode](https://leetcode.com/problems/count-primes/)

## Example 1

**Input:** `countPrimes(10)`

**Output:** `4`

**Explanation:** The primes in the inclusive range are 2, 3, 5, and 7.

## Example 2

**Input:** `countPrimes(2)`

**Output:** `1`

**Explanation:** The endpoint 2 is included, so the count is 1.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

For every integer through n, test divisibility with a full scan.

Repeated testing treats every candidate independently. A sieve shares the work: marking multiples of one prime rules out many composite candidates at once.

### Algorithm

1. Start the count at 0.
2. Visit each candidate from 2 through n, including n.
3. Test each candidate using the full divisor-scan helper.
4. Count the candidates that are prime.

### Key Points

Start the count at 0. Count the candidates that are prime.

### Dry Run

Input: `countPrimes(10)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set count to 0 | `n=10, count=0` |
| 2 | Visit the next value of i: 2 | `n=10, count=0, i=2` |
| 3 | Set count to count + 1 | `n=10, count=1, i=2` |
| 4 | Visit the next value of i: 3 | `n=10, count=1, i=3` |
| 5 | Set count to count + 1 | `n=10, count=2, i=3` |
| 6 | Visit the next value of i: 4 | `n=10, count=2, i=4` |
| 7 | Visit the next value of i: 5 | `n=10, count=2, i=5` |
| 8 | Set count to count + 1 | `n=10, count=3, i=5` |
| 9 | Visit the next value of i: 6 | `n=10, count=3, i=6` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `4` |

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

    public static int countPrimes(int n) {
        int count = 0;
        for (int i = 2; i < n + 1; i += 1) {
            if (isPrime(i)) {
                count = count + 1;
            }
        }
        return count;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.countPrimes(10));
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

function countPrimes(n) {
    let count = 0;
    for (let i = 2; i < n + 1; i += 1) {
        if (isPrime(i)) {
            count = count + 1;
        }
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countPrimes(10)));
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

function countPrimes(n: number): number {
    let count: number = 0;
    for (let i = 2; i < n + 1; i += 1) {
        if (isPrime(i)) {
            count = count + 1;
        }
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countPrimes(10)));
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

def countPrimes(n: int) -> int:
    count: int = 0
    for i in range(2, n + 1):
        if isPrime(i):
            count = count + 1
    return count

# Driver code
if __name__ == "__main__":
    print(countPrimes(10))
```

**Output:**

```text
4
```

### Complexity Analysis

- **Time Complexity:** O(n²) upper bound.
- **Space Complexity:** O(1).

## Better Approach

### Approach

Repeated primality testing with the inclusive endpoint corrected and square-root primality helper included.

Repeated testing treats every candidate independently. A sieve shares the work: marking multiples of one prime rules out many composite candidates at once.

### Algorithm

1. Visit each candidate from 2 through n.
2. Use square-root trial division to test primality.
3. Increase the count for each prime and return the count.

### Key Points

Visit each candidate from 2 through n. Increase the count for each prime and return the count.

### Dry Run

Input: `countPrimes(10)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set count to 0 | `n=10, count=0` |
| 2 | Visit the next value of i: 2 | `n=10, count=0, i=2` |
| 3 | Set count to count + 1 | `n=10, count=1, i=2` |
| 4 | Visit the next value of i: 3 | `n=10, count=1, i=3` |
| 5 | Set count to count + 1 | `n=10, count=2, i=3` |
| 6 | Visit the next value of i: 4 | `n=10, count=2, i=4` |
| 7 | Visit the next value of i: 5 | `n=10, count=2, i=5` |
| 8 | Set count to count + 1 | `n=10, count=3, i=5` |
| 9 | Visit the next value of i: 6 | `n=10, count=3, i=6` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `4` |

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

    public static int countPrimes(int n) {
        int count = 0;
        for (int i = 2; i < n + 1; i += 1) {
            if (isPrime(i)) {
                count = count + 1;
            }
        }
        return count;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.countPrimes(10));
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

function countPrimes(n) {
    let count = 0;
    for (let i = 2; i < n + 1; i += 1) {
        if (isPrime(i)) {
            count = count + 1;
        }
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countPrimes(10)));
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

function countPrimes(n: number): number {
    let count: number = 0;
    for (let i = 2; i < n + 1; i += 1) {
        if (isPrime(i)) {
            count = count + 1;
        }
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countPrimes(10)));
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

def countPrimes(n: int) -> int:
    count: int = 0
    for i in range(2, n + 1):
        if isPrime(i):
            count = count + 1
    return count

# Driver code
if __name__ == "__main__":
    print(countPrimes(10))
```

**Output:**

```text
4
```

### Complexity Analysis

- **Time Complexity:** O(n√n) upper bound.
- **Space Complexity:** O(1).

## Optimal Approach

### Approach

Sieve of Eratosthenes: mark multiples of each unmarked p, starting at p². Count the unmarked integers from 2 to n.

Repeated testing treats every candidate independently. A sieve shares the work: marking multiples of one prime rules out many composite candidates at once.

### Algorithm

1. Return 0 when n is less than 2.
2. Create a composite-marker list for indices 0 through n.
3. For each unmarked p through sqrt(n), mark its multiples starting at p².
4. Count unmarked indices from 2 through n.

### Key Points

Return 0 when n is less than 2. Count unmarked indices from 2 through n.

### Dry Run

Input: `countPrimes(10)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set composite to an empty list | `n=10, composite=[]` |
| 2 | Visit the next value of i: 0 | `n=10, composite=[], i=0` |
| 3 | Append 0 to composite | `n=10, composite=[0], i=0` |
| 4 | Visit the next value of i: 1 | `n=10, composite=[0], i=1` |
| 5 | Append 0 to composite | `n=10, composite=[0, 0], i=1` |
| 6 | Visit the next value of i: 2 | `n=10, composite=[0, 0], i=2` |
| 7 | Append 0 to composite | `n=10, composite=[0, 0, 0], i=2` |
| 8 | Visit the next value of i: 3 | `n=10, composite=[0, 0, 0], i=3` |
| 9 | Append 0 to composite | `n=10, composite=[0, 0, 0, 0], i=3` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `4` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int countPrimes(int n) {
        if (n < 2) {
            return 0;
        }
        ArrayList<Integer> composite = new ArrayList<>();
        for (int i = 0; i < n + 1; i += 1) {
            composite.add(0);
        }
        int p = 2;
        while (p * p <= n) {
            if (composite.get(p) == 0) {
                for (int multiple = p * p; multiple < n + 1; multiple += p) {
                    composite.set(multiple, 1);
                }
            }
            p = p + 1;
        }
        int count = 0;
        for (int i = 2; i < n + 1; i += 1) {
            if (composite.get(i) == 0) {
                count = count + 1;
            }
        }
        return count;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.countPrimes(10));
    }
}
```

#### JavaScript

```javascript
function countPrimes(n) {
    if (n < 2) {
        return 0;
    }
    let composite = [];
    for (let i = 0; i < n + 1; i += 1) {
        composite.push(0);
    }
    let p = 2;
    while (p * p <= n) {
        if (composite[p] == 0) {
            for (let multiple = p * p; multiple < n + 1; multiple += p) {
                composite[multiple] = 1;
            }
        }
        p = p + 1;
    }
    let count = 0;
    for (let i = 2; i < n + 1; i += 1) {
        if (composite[i] == 0) {
            count = count + 1;
        }
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countPrimes(10)));
```

#### TypeScript

```typescript
function countPrimes(n: number): number {
    if (n < 2) {
        return 0;
    }
    let composite: number[] = [];
    for (let i = 0; i < n + 1; i += 1) {
        composite.push(0);
    }
    let p: number = 2;
    while (p * p <= n) {
        if (composite[p] == 0) {
            for (let multiple = p * p; multiple < n + 1; multiple += p) {
                composite[multiple] = 1;
            }
        }
        p = p + 1;
    }
    let count: number = 0;
    for (let i = 2; i < n + 1; i += 1) {
        if (composite[i] == 0) {
            count = count + 1;
        }
    }
    return count;
}

// Driver code
console.log(JSON.stringify(countPrimes(10)));
```

#### Python

```python
def countPrimes(n: int) -> int:
    if n < 2:
        return 0
    composite: list[int] = []
    for i in range(n + 1):
        composite.append(0)
    p: int = 2
    while p * p <= n:
        if composite[p] == 0:
            for multiple in range(p * p, n + 1, p):
                composite[multiple] = 1
        p = p + 1
    count: int = 0
    for i in range(2, n + 1):
        if composite[i] == 0:
            count = count + 1
    return count

# Driver code
if __name__ == "__main__":
    print(countPrimes(10))
```

**Output:**

```text
4
```

### Complexity Analysis

- **Time Complexity:** O(n log log n).
- **Space Complexity:** O(n).
