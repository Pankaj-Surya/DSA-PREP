# Divisors of a Number

[Open this problem with clickable language tabs](../preview/13-divisors-of-a-number.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Return the positive divisors of |n| in ascending order. For n = 0 return [] as a sentinel. To match your print-and-count interface, print each returned item and return the list length.

**Problem links:** [LeetCode](https://leetcode.com/problems/number-of-common-factors/) · [GFG](https://www.geeksforgeeks.org/problems/all-divisors-of-a-number/1)

## Example 1

**Input:** `divisors(12)`

**Output:** `[1, 2, 3, 4, 6, 12]`

**Explanation:** Each listed value divides 12 with remainder zero, and the list is sorted.

## Example 2

**Input:** `divisors(-7)`

**Output:** `[1, 7]`

**Explanation:** Use the magnitude 7, whose positive divisors are 1 and 7.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

The full scan, adapted to return a list.

Divisors come in pairs i and n / i. For a perfect square the two members of the middle pair are equal, so that value must appear only once.

### Algorithm

1. Take the absolute value and create an empty result list.
2. Try every integer from 1 through n.
3. Append the candidates that divide n.
4. Return the list; a zero input produces the sentinel empty list.

### Key Points

Take the absolute value and create an empty result list. Return the list; a zero input produces the sentinel empty list.

### Dry Run

Input: `divisors(12)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set result to an empty list | `n=12, result=[]` |
| 2 | Visit the next value of i: 1 | `n=12, result=[], i=1` |
| 3 | Append i to result | `n=12, result=[1], i=1` |
| 4 | Visit the next value of i: 2 | `n=12, result=[1], i=2` |
| 5 | Append i to result | `n=12, result=[1, 2], i=2` |
| 6 | Visit the next value of i: 3 | `n=12, result=[1, 2], i=3` |
| 7 | Append i to result | `n=12, result=[1, 2, 3], i=3` |
| 8 | Visit the next value of i: 4 | `n=12, result=[1, 2, 3], i=4` |
| 9 | Append i to result | `n=12, result=[1, 2, 3, 4], i=4` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `[1, 2, 3, 4, 6, 12]` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static ArrayList<Integer> divisors(int n) {
        // Work with the positive magnitude when finding divisors.
        n = Math.abs(n);
        ArrayList<Integer> result = new ArrayList<>();
        for (int i = 1; i < n + 1; i += 1) {
            if (n % i == 0) {
                result.add(i);
            }
        }
        return result;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.divisors(12));
    }
}
```

#### JavaScript

```javascript
function divisors(n) {
    // Work with the positive magnitude when finding divisors.
    n = Math.abs(n);
    let result = [];
    for (let i = 1; i < n + 1; i += 1) {
        if (n % i == 0) {
            result.push(i);
        }
    }
    return result;
}

// Driver code
console.log(JSON.stringify(divisors(12)));
```

#### TypeScript

```typescript
function divisors(n: number): number[] {
    // Work with the positive magnitude when finding divisors.
    n = Math.abs(n);
    let result: number[] = [];
    for (let i = 1; i < n + 1; i += 1) {
        if (n % i == 0) {
            result.push(i);
        }
    }
    return result;
}

// Driver code
console.log(JSON.stringify(divisors(12)));
```

#### Python

```python
def divisors(n: int) -> list[int]:
    # Work with the positive magnitude when finding divisors.
    n = abs(n)
    result: list[int] = []
    for i in range(1, n + 1):
        if n % i == 0:
            result.append(i)
    return result

# Driver code
if __name__ == "__main__":
    print(divisors(12))
```

**Output:**

```text
[1, 2, 3, 4, 6, 12]
```

### Complexity Analysis

- **Time Complexity:** O(|n|).
- **Space Complexity:** O(k) output; O(1) auxiliary.

## Better Approach

### Approach

Collect divisor pairs through sqrt(|n|), then sort. Do not add a square root twice.

Divisors come in pairs i and n / i. For a perfect square the two members of the middle pair are equal, so that value must appear only once.

### Algorithm

1. Scan candidates i through sqrt(n).
2. For each exact divisor, append i and its partner n / i.
3. Avoid duplicating a square-root divisor.
4. Sort the collected values and return them.

### Key Points

Scan candidates i through sqrt(n). Sort the collected values and return them.

### Dry Run

Input: `divisors(12)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set result to an empty list | `n=12, result=[]` |
| 2 | Set i to 1 | `n=12, result=[], i=1` |
| 3 | Append i to result | `n=12, result=[1], i=1` |
| 4 | Set pairedDivisor to the integer quotient of n divided by i | `n=12, result=[1], i=1, pairedDivisor=12` |
| 5 | Append pairedDivisor to result | `n=12, result=[1, 12], i=1, pairedDivisor=12` |
| 6 | Set i to i + 1 | `n=12, result=[1, 12], i=2, pairedDivisor=12` |
| 7 | Append i to result | `n=12, result=[1, 12, 2], i=2, pairedDivisor=12` |
| 8 | Set pairedDivisor to the integer quotient of n divided by i | `n=12, result=[1, 12, 2], i=2, pairedDivisor=6` |
| 9 | Append pairedDivisor to result | `n=12, result=[1, 12, 2, 6], i=2, pairedDivisor=6` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `[1, 2, 3, 4, 6, 12]` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static ArrayList<Integer> divisors(int n) {
        // Work with the positive magnitude when finding divisors.
        n = Math.abs(n);
        ArrayList<Integer> result = new ArrayList<>();
        int i = 1;
        while (i * i <= n) {
            if (n % i == 0) {
                result.add(i);
                int pairedDivisor = n / i;
                if (i != pairedDivisor) {
                    result.add((pairedDivisor));
                }
            }
            i = i + 1;
        }
        Collections.sort(result);
        return result;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.divisors(12));
    }
}
```

#### JavaScript

```javascript
function divisors(n) {
    // Work with the positive magnitude when finding divisors.
    n = Math.abs(n);
    let result = [];
    let i = 1;
    while (i * i <= n) {
        if (n % i == 0) {
            result.push(i);
            let pairedDivisor = Math.floor(n / i);
            if (i != pairedDivisor) {
                result.push(pairedDivisor);
            }
        }
        i = i + 1;
    }
    result.sort((a, b) => a - b);
    return result;
}

// Driver code
console.log(JSON.stringify(divisors(12)));
```

#### TypeScript

```typescript
function divisors(n: number): number[] {
    // Work with the positive magnitude when finding divisors.
    n = Math.abs(n);
    let result: number[] = [];
    let i: number = 1;
    while (i * i <= n) {
        if (n % i == 0) {
            result.push(i);
            let pairedDivisor: number = Math.floor(n / i);
            if (i != pairedDivisor) {
                result.push(pairedDivisor);
            }
        }
        i = i + 1;
    }
    result.sort((a, b) => a - b);
    return result;
}

// Driver code
console.log(JSON.stringify(divisors(12)));
```

#### Python

```python
def divisors(n: int) -> list[int]:
    # Work with the positive magnitude when finding divisors.
    n = abs(n)
    result: list[int] = []
    i: int = 1
    while i * i <= n:
        if n % i == 0:
            result.append(i)
            pairedDivisor: int = n // i
            if i != pairedDivisor:
                result.append(pairedDivisor)
        i = i + 1
    result.sort()
    return result

# Driver code
if __name__ == "__main__":
    print(divisors(12))
```

**Output:**

```text
[1, 2, 3, 4, 6, 12]
```

### Complexity Analysis

- **Time Complexity:** O(√|n| + k log k).
- **Space Complexity:** O(k) output and up to O(k) sorting workspace.

## Optimal Approach

### Approach

First append small divisors in increasing order. Then walk the same candidate range backwards and append their larger partners. This produces sorted output without sorting.

Divisors come in pairs i and n / i. For a perfect square the two members of the middle pair are equal, so that value must appear only once.

### Algorithm

1. Scan through sqrt(n) and append the small divisors in ascending order.
2. Walk the same candidate range backwards.
3. Append each larger partner n / i, skipping the duplicated square root.
4. Return the already sorted result.

### Key Points

Scan through sqrt(n) and append the small divisors in ascending order. Return the already sorted result.

### Dry Run

Input: `divisors(12)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set result to an empty list | `n=12, result=[]` |
| 2 | Set i to 1 | `n=12, result=[], i=1` |
| 3 | Append i to result | `n=12, result=[1], i=1` |
| 4 | Set i to i + 1 | `n=12, result=[1], i=2` |
| 5 | Append i to result | `n=12, result=[1, 2], i=2` |
| 6 | Set i to i + 1 | `n=12, result=[1, 2], i=3` |
| 7 | Append i to result | `n=12, result=[1, 2, 3], i=3` |
| 8 | Set i to i + 1 | `n=12, result=[1, 2, 3], i=4` |
| 9 | Set i to i - 1 | `n=12, result=[1, 2, 3], i=3` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `[1, 2, 3, 4, 6, 12]` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static ArrayList<Integer> divisors(int n) {
        // Work with the positive magnitude when finding divisors.
        n = Math.abs(n);
        ArrayList<Integer> result = new ArrayList<>();
        int i = 1;
        while (i * i <= n) {
            if (n % i == 0) {
                result.add(i);
            }
            i = i + 1;
        }
        i = i - 1;
        while (i >= 1) {
            int pairedDivisor = n / i;
            if (n % i == 0 && i != pairedDivisor) {
                result.add((pairedDivisor));
            }
            i = i - 1;
        }
        return result;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.divisors(12));
    }
}
```

#### JavaScript

```javascript
function divisors(n) {
    // Work with the positive magnitude when finding divisors.
    n = Math.abs(n);
    let result = [];
    let i = 1;
    while (i * i <= n) {
        if (n % i == 0) {
            result.push(i);
        }
        i = i + 1;
    }
    i = i - 1;
    while (i >= 1) {
        let pairedDivisor = Math.floor(n / i);
        if (n % i == 0 && i != pairedDivisor) {
            result.push(pairedDivisor);
        }
        i = i - 1;
    }
    return result;
}

// Driver code
console.log(JSON.stringify(divisors(12)));
```

#### TypeScript

```typescript
function divisors(n: number): number[] {
    // Work with the positive magnitude when finding divisors.
    n = Math.abs(n);
    let result: number[] = [];
    let i: number = 1;
    while (i * i <= n) {
        if (n % i == 0) {
            result.push(i);
        }
        i = i + 1;
    }
    i = i - 1;
    while (i >= 1) {
        let pairedDivisor: number = Math.floor(n / i);
        if (n % i == 0 && i != pairedDivisor) {
            result.push(pairedDivisor);
        }
        i = i - 1;
    }
    return result;
}

// Driver code
console.log(JSON.stringify(divisors(12)));
```

#### Python

```python
def divisors(n: int) -> list[int]:
    # Work with the positive magnitude when finding divisors.
    n = abs(n)
    result: list[int] = []
    i: int = 1
    while i * i <= n:
        if n % i == 0:
            result.append(i)
        i = i + 1
    i = i - 1
    while i >= 1:
        pairedDivisor: int = n // i
        if n % i == 0 and i != pairedDivisor:
            result.append(pairedDivisor)
        i = i - 1
    return result

# Driver code
if __name__ == "__main__":
    print(divisors(12))
```

**Output:**

```text
[1, 2, 3, 4, 6, 12]
```

### Complexity Analysis

- **Time Complexity:** O(√|n|).
- **Space Complexity:** O(k) output; O(1) auxiliary.
