# Find Fibonacci Number

[Open this problem with clickable language tabs](../preview/14-fibonacci-number.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Return F(n), where F(0) = 0, F(1) = 1. Return -1 for negative input. Use 0 <= n <= 30 in the shared examples.

**Problem links:** [LeetCode](https://leetcode.com/problems/fibonacci-number/description/) · [GFG](https://www.geeksforgeeks.org/problems/nth-fibonacci-number1335/1)

## Example 1

**Input:** `fib(5)`

**Output:** `5`

**Explanation:** The sequence starts 0, 1, 1, 2, 3, 5, so F(5) = 5.

## Example 2

**Input:** `fib(0)`

**Output:** `0`

**Explanation:** F(0) is the starting value 0.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

Direct recursion repeats the same subproblems many times. Useful for understanding the recurrence, but slow.

Every next Fibonacci value is the sum of the previous two. Iteration avoids recomputing earlier values; fast doubling computes an entire doubled index from a pair of adjacent values.

### Algorithm

1. Return -1 for negative input.
2. Return n when n is 0 or 1.
3. Recursively compute F(n - 1) and F(n - 2).
4. Add both results and return the sum.

### Key Points

Return -1 for negative input. Add both results and return the sum.

### Dry Run

Input: `fib(5)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set previous to fib(n - 1) | `n=2, previous=1` |
| 2 | Return n | `n=0` |
| 3 | Set beforePrevious to fib(n - 2) | `n=2, previous=1, beforePrevious=0` |
| 4 | Set result to previous + beforePrevious | `n=2, previous=1, beforePrevious=0, result=1` |
| 5 | Set previous to fib(n - 1) | `n=3, previous=1` |
| 6 | Return result | `n=1` |
| 7 | Set beforePrevious to fib(n - 2) | `n=3, previous=1, beforePrevious=1` |
| 8 | Set result to previous + beforePrevious | `n=3, previous=1, beforePrevious=1, result=2` |
| 9 | Set previous to fib(n - 1) | `n=4, previous=2` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `5` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int fib(int n) {
        if (n < 0) {
            return -1;
        }
        if (n <= 1) {
            return n;
        }
        int previous = fib(n - 1);
        int beforePrevious = fib(n - 2);
        int result = previous + beforePrevious;
        return result;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.fib(5));
    }
}
```

#### JavaScript

```javascript
function fib(n) {
    if (n < 0) {
        return -1;
    }
    if (n <= 1) {
        return n;
    }
    let previous = fib(n - 1);
    let beforePrevious = fib(n - 2);
    let result = previous + beforePrevious;
    return result;
}

// Driver code
console.log(JSON.stringify(fib(5)));
```

#### TypeScript

```typescript
function fib(n: number): number {
    if (n < 0) {
        return -1;
    }
    if (n <= 1) {
        return n;
    }
    let previous: number = fib(n - 1);
    let beforePrevious: number = fib(n - 2);
    let result: number = previous + beforePrevious;
    return result;
}

// Driver code
console.log(JSON.stringify(fib(5)));
```

#### Python

```python
def fib(n: int) -> int:
    if n < 0:
        return -1
    if n <= 1:
        return n
    previous: int = fib(n - 1)
    beforePrevious: int = fib(n - 2)
    result: int = previous + beforePrevious
    return result

# Driver code
if __name__ == "__main__":
    print(fib(5))
```

**Output:**

```text
5
```

### Complexity Analysis

- **Time Complexity:** O(2ⁿ) upper bound.
- **Space Complexity:** O(n) call stack.

## Better Approach

### Approach

Retain only the two previous Fibonacci values. Recommended for learning and typical small inputs.

Every next Fibonacci value is the sum of the previous two. Iteration avoids recomputing earlier values; fast doubling computes an entire doubled index from a pair of adjacent values.

### Algorithm

1. Return -1 for negative input.
2. Start the pair at previous = 0 and current = 1.
3. Repeat n times: add the pair, then shift both values one position forward.
4. Return previous, which now holds F(n).

### Key Points

Return -1 for negative input. Return previous, which now holds F(n).

### Dry Run

Input: `fib(5)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set previous to 0 | `n=5, previous=0` |
| 2 | Set current to 1 | `n=5, previous=0, current=1` |
| 3 | Visit the next value of i: 0 | `n=5, previous=0, current=1, i=0` |
| 4 | Set nextValue to previous + current | `n=5, previous=0, current=1, i=0, nextValue=1` |
| 5 | Set previous to current | `n=5, previous=1, current=1, i=0, nextValue=1` |
| 6 | Visit the next value of i: 1 | `n=5, previous=1, current=1, i=1, nextValue=1` |
| 7 | Set nextValue to previous + current | `n=5, previous=1, current=1, i=1, nextValue=2` |
| 8 | Set current to nextValue | `n=5, previous=1, current=2, i=1, nextValue=2` |
| 9 | Visit the next value of i: 2 | `n=5, previous=1, current=2, i=2, nextValue=2` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `5` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int fib(int n) {
        if (n < 0) {
            return -1;
        }
        int previous = 0;
        int current = 1;
        for (int i = 0; i < n; i += 1) {
            int nextValue = previous + current;
            previous = current;
            current = nextValue;
        }
        return previous;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.fib(5));
    }
}
```

#### JavaScript

```javascript
function fib(n) {
    if (n < 0) {
        return -1;
    }
    let previous = 0;
    let current = 1;
    for (let i = 0; i < n; i += 1) {
        let nextValue = previous + current;
        previous = current;
        current = nextValue;
    }
    return previous;
}

// Driver code
console.log(JSON.stringify(fib(5)));
```

#### TypeScript

```typescript
function fib(n: number): number {
    if (n < 0) {
        return -1;
    }
    let previous: number = 0;
    let current: number = 1;
    for (let i = 0; i < n; i += 1) {
        let nextValue: number = previous + current;
        previous = current;
        current = nextValue;
    }
    return previous;
}

// Driver code
console.log(JSON.stringify(fib(5)));
```

#### Python

```python
def fib(n: int) -> int:
    if n < 0:
        return -1
    previous: int = 0
    current: int = 1
    for i in range(n):
        nextValue: int = previous + current
        previous = current
        current = nextValue
    return previous

# Driver code
if __name__ == "__main__":
    print(fib(5))
```

**Output:**

```text
5
```

### Complexity Analysis

- **Time Complexity:** O(n).
- **Space Complexity:** O(1).

## Optimal Approach

### Approach

Optional advanced fast doubling: if a = F(k) and b = F(k + 1), then F(2k) = a(2b - a), F(2k + 1) = a² + b². Read the bits of n from left to right and update this pair.

Every next Fibonacci value is the sum of the previous two. Iteration avoids recomputing earlier values; fast doubling computes an entire doubled index from a pair of adjacent values.

### Algorithm

1. Handle negative input and zero.
2. Locate the highest binary place in n.
3. Maintain a = F(k) and b = F(k + 1) for the processed prefix k.
4. Use c = a(2b - a) and d = a² + b² to double the prefix.
5. Use the next bit to choose (c, d) or (d, c + d), then continue.
6. Return a after processing all bits.

### Key Points

Handle negative input and zero. Return a after processing all bits.

### Dry Run

Input: `fib(5)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set bit to 1 | `n=5, bit=1` |
| 2 | Set bit to bit * 2 | `n=5, bit=2` |
| 3 | Set bit to bit * 2 | `n=5, bit=4` |
| 4 | Set a to 0 | `n=5, bit=4, a=0` |
| 5 | Set b to 1 | `n=5, bit=4, a=0, b=1` |
| 6 | Set twiceB to 2 * b | `n=5, bit=4, a=0, b=1, twiceB=2` |
| 7 | Set difference to twiceB - a | `n=5, bit=4, a=0, b=1, twiceB=2, difference=2` |
| 8 | Set c to a * difference | `n=5, bit=4, a=0, b=1, twiceB=2, difference=2, c=0` |
| 9 | Set squareA to a * a | `n=5, bit=4, a=0, b=1, twiceB=2, difference=2, c=0, squareA=0` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `5` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int fib(int n) {
        if (n < 0) {
            return -1;
        }
        if (n == 0) {
            return 0;
        }
        int bit = 1;
        while (bit <= n / 2) {
            bit = bit * 2;
        }
        int a = 0;
        int b = 1;
        while (bit > 0) {
            int twiceB = 2 * b;
            int difference = twiceB - a;
            int c = a * difference;
            int squareA = a * a;
            int squareB = b * b;
            int d = squareA + squareB;
            int prefix = n / bit;
            int currentBit = prefix % 2;
            if (currentBit == 0) {
                a = c;
                b = d;
            }
            else {
                a = d;
                b = c + d;
            }
            bit = bit / 2;
        }
        return a;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.fib(5));
    }
}
```

#### JavaScript

```javascript
function fib(n) {
    if (n < 0) {
        return -1;
    }
    if (n == 0) {
        return 0;
    }
    let bit = 1;
    while (bit <= Math.floor(n / 2)) {
        bit = bit * 2;
    }
    let a = 0;
    let b = 1;
    while (bit > 0) {
        let twiceB = 2 * b;
        let difference = twiceB - a;
        let c = a * difference;
        let squareA = a * a;
        let squareB = b * b;
        let d = squareA + squareB;
        let prefix = Math.floor(n / bit);
        let currentBit = prefix % 2;
        if (currentBit == 0) {
            a = c;
            b = d;
        }
        else {
            a = d;
            b = c + d;
        }
        bit = Math.floor(bit / 2);
    }
    return a;
}

// Driver code
console.log(JSON.stringify(fib(5)));
```

#### TypeScript

```typescript
function fib(n: number): number {
    if (n < 0) {
        return -1;
    }
    if (n == 0) {
        return 0;
    }
    let bit: number = 1;
    while (bit <= Math.floor(n / 2)) {
        bit = bit * 2;
    }
    let a: number = 0;
    let b: number = 1;
    while (bit > 0) {
        let twiceB: number = 2 * b;
        let difference: number = twiceB - a;
        let c: number = a * difference;
        let squareA: number = a * a;
        let squareB: number = b * b;
        let d: number = squareA + squareB;
        let prefix: number = Math.floor(n / bit);
        let currentBit: number = prefix % 2;
        if (currentBit == 0) {
            a = c;
            b = d;
        }
        else {
            a = d;
            b = c + d;
        }
        bit = Math.floor(bit / 2);
    }
    return a;
}

// Driver code
console.log(JSON.stringify(fib(5)));
```

#### Python

```python
def fib(n: int) -> int:
    if n < 0:
        return -1
    if n == 0:
        return 0
    bit: int = 1
    while bit <= n // 2:
        bit = bit * 2
    a: int = 0
    b: int = 1
    while bit > 0:
        twiceB: int = 2 * b
        difference: int = twiceB - a
        c: int = a * difference
        squareA: int = a * a
        squareB: int = b * b
        d: int = squareA + squareB
        prefix: int = n // bit
        currentBit: int = prefix % 2
        if currentBit == 0:
            a = c
            b = d
        else:
            a = d
            b = c + d
        bit = bit // 2
    return a

# Driver code
if __name__ == "__main__":
    print(fib(5))
```

**Output:**

```text
5
```

### Complexity Analysis

- **Time Complexity:** O(log(n + 1)) arithmetic operations.
- **Space Complexity:** O(1) fixed-width variables.
