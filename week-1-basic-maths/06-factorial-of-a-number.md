# Factorial of a Given Number

[Open this problem with clickable language tabs](../preview/06-factorial-of-a-number.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Return n!, with 0! = 1. Return -1 for negative input. Use n <= 12 for the shared Java int examples.

**Problem links:** [GFG](https://www.geeksforgeeks.org/problems/factorial5739/1)

## Example 1

**Input:** `factorial(5)`

**Output:** `120`

**Explanation:** 5! = 1 × 2 × 3 × 4 × 5 = 120.

## Example 2

**Input:** `factorial(0)`

**Output:** `1`

**Explanation:** The empty product is defined as 1, so 0! = 1.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

Use the recursive definition n! = n × (n - 1)!.

Factorial is a product, so every integer from 1 through n must contribute exactly once. Starting with 1 also gives the correct answer when the product has no factors.

### Algorithm

1. Return -1 for negative input.
2. Return 1 for n equal to 0 or 1.
3. Recursively compute the factorial of n - 1.
4. Multiply that result by n and return it.

### Key Points

Return -1 for negative input. Multiply that result by n and return it.

### Dry Run

Input: `factorial(5)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set smallerFactorial to factorial(n - 1) | `n=2, smallerFactorial=1` |
| 2 | Set result to n * smallerFactorial | `n=2, smallerFactorial=1, result=2` |
| 3 | Set smallerFactorial to factorial(n - 1) | `n=3, smallerFactorial=2` |
| 4 | Set result to n * smallerFactorial | `n=3, smallerFactorial=2, result=6` |
| 5 | Set smallerFactorial to factorial(n - 1) | `n=4, smallerFactorial=6` |
| 6 | Set result to n * smallerFactorial | `n=4, smallerFactorial=6, result=24` |
| 7 | Set smallerFactorial to factorial(n - 1) | `n=5, smallerFactorial=24` |
| 8 | Set result to n * smallerFactorial | `n=5, smallerFactorial=24, result=120` |
| Result | Return | `120` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int factorial(int n) {
        if (n < 0) {
            return -1;
        }
        if (n <= 1) {
            return 1;
        }
        int smallerFactorial = factorial(n - 1);
        int result = n * smallerFactorial;
        return result;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.factorial(5));
    }
}
```

#### JavaScript

```javascript
function factorial(n) {
    if (n < 0) {
        return -1;
    }
    if (n <= 1) {
        return 1;
    }
    let smallerFactorial = factorial(n - 1);
    let result = n * smallerFactorial;
    return result;
}

// Driver code
console.log(JSON.stringify(factorial(5)));
```

#### TypeScript

```typescript
function factorial(n: number): number {
    if (n < 0) {
        return -1;
    }
    if (n <= 1) {
        return 1;
    }
    let smallerFactorial: number = factorial(n - 1);
    let result: number = n * smallerFactorial;
    return result;
}

// Driver code
console.log(JSON.stringify(factorial(5)));
```

#### Python

```python
def factorial(n: int) -> int:
    if n < 0:
        return -1
    if n <= 1:
        return 1
    smallerFactorial: int = factorial(n - 1)
    result: int = n * smallerFactorial
    return result

# Driver code
if __name__ == "__main__":
    print(factorial(5))
```

**Output:**

```text
120
```

### Complexity Analysis

- **Time Complexity:** O(n).
- **Space Complexity:** O(n) call stack.

## Better Approach

### Approach

Use iterative multiplication; it removes recursion stack space.

Factorial is a product, so every integer from 1 through n must contribute exactly once. Starting with 1 also gives the correct answer when the product has no factors.

### Algorithm

1. Return -1 for negative input and initialize fact to 1.
2. Visit every integer from 2 through n, including n.
3. Multiply fact by the current integer.
4. Return fact; when n is 0 or 1, no multiplication is needed.

### Key Points

Return -1 for negative input and initialize fact to 1. Return fact; when n is 0 or 1, no multiplication is needed.

### Dry Run

Input: `factorial(5)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set fact to 1 | `n=5, fact=1` |
| 2 | Visit the next value of i: 2 | `n=5, fact=1, i=2` |
| 3 | Set fact to fact * i | `n=5, fact=2, i=2` |
| 4 | Visit the next value of i: 3 | `n=5, fact=2, i=3` |
| 5 | Set fact to fact * i | `n=5, fact=6, i=3` |
| 6 | Visit the next value of i: 4 | `n=5, fact=6, i=4` |
| 7 | Set fact to fact * i | `n=5, fact=24, i=4` |
| 8 | Visit the next value of i: 5 | `n=5, fact=24, i=5` |
| 9 | Set fact to fact * i | `n=5, fact=120, i=5` |
| Result | Return | `120` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int factorial(int n) {
        if (n < 0) {
            return -1;
        }
        int fact = 1;
        for (int i = 2; i < n + 1; i += 1) {
            // Multiply by this factor; do not add the old product.
            fact = fact * i;
        }
        return fact;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.factorial(5));
    }
}
```

#### JavaScript

```javascript
function factorial(n) {
    if (n < 0) {
        return -1;
    }
    let fact = 1;
    for (let i = 2; i < n + 1; i += 1) {
        // Multiply by this factor; do not add the old product.
        fact = fact * i;
    }
    return fact;
}

// Driver code
console.log(JSON.stringify(factorial(5)));
```

#### TypeScript

```typescript
function factorial(n: number): number {
    if (n < 0) {
        return -1;
    }
    let fact: number = 1;
    for (let i = 2; i < n + 1; i += 1) {
        // Multiply by this factor; do not add the old product.
        fact = fact * i;
    }
    return fact;
}

// Driver code
console.log(JSON.stringify(factorial(5)));
```

#### Python

```python
def factorial(n: int) -> int:
    if n < 0:
        return -1
    fact: int = 1
    for i in range(2, n + 1):
        # Multiply by this factor; do not add the old product.
        fact = fact * i
    return fact

# Driver code
if __name__ == "__main__":
    print(factorial(5))
```

**Output:**

```text
120
```

### Complexity Analysis

- **Time Complexity:** O(n).
- **Space Complexity:** O(1).

## Optimal Approach

### Approach

Same iterative solution, optimal among these basic multiplication approaches. No separate faster exact method is claimed here.

Factorial is a product, so every integer from 1 through n must contribute exactly once. Starting with 1 also gives the correct answer when the product has no factors.

### Algorithm

1. Use the same iterative multiplication as the better approach.
2. Keep only the running product, avoiding a recursion stack.
3. Return the exact product within the stated numeric range.

### Key Points

Use the same iterative multiplication as the better approach. Return the exact product within the stated numeric range. This uses the same algorithm as the better approach; a distinct improvement is not claimed.

### Dry Run

Input: `factorial(5)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set fact to 1 | `n=5, fact=1` |
| 2 | Visit the next value of i: 2 | `n=5, fact=1, i=2` |
| 3 | Set fact to fact * i | `n=5, fact=2, i=2` |
| 4 | Visit the next value of i: 3 | `n=5, fact=2, i=3` |
| 5 | Set fact to fact * i | `n=5, fact=6, i=3` |
| 6 | Visit the next value of i: 4 | `n=5, fact=6, i=4` |
| 7 | Set fact to fact * i | `n=5, fact=24, i=4` |
| 8 | Visit the next value of i: 5 | `n=5, fact=24, i=5` |
| 9 | Set fact to fact * i | `n=5, fact=120, i=5` |
| Result | Return | `120` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static int factorial(int n) {
        if (n < 0) {
            return -1;
        }
        int fact = 1;
        for (int i = 2; i < n + 1; i += 1) {
            // Multiply by this factor; do not add the old product.
            fact = fact * i;
        }
        return fact;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.factorial(5));
    }
}
```

#### JavaScript

```javascript
function factorial(n) {
    if (n < 0) {
        return -1;
    }
    let fact = 1;
    for (let i = 2; i < n + 1; i += 1) {
        // Multiply by this factor; do not add the old product.
        fact = fact * i;
    }
    return fact;
}

// Driver code
console.log(JSON.stringify(factorial(5)));
```

#### TypeScript

```typescript
function factorial(n: number): number {
    if (n < 0) {
        return -1;
    }
    let fact: number = 1;
    for (let i = 2; i < n + 1; i += 1) {
        // Multiply by this factor; do not add the old product.
        fact = fact * i;
    }
    return fact;
}

// Driver code
console.log(JSON.stringify(factorial(5)));
```

#### Python

```python
def factorial(n: int) -> int:
    if n < 0:
        return -1
    fact: int = 1
    for i in range(2, n + 1):
        # Multiply by this factor; do not add the old product.
        fact = fact * i
    return fact

# Driver code
if __name__ == "__main__":
    print(factorial(5))
```

**Output:**

```text
120
```

### Complexity Analysis

- **Time Complexity:** O(n).
- **Space Complexity:** O(1).
