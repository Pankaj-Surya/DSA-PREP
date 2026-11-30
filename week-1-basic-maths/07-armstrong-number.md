# Check if the Number is Armstrong

[Open this problem with clickable language tabs](../preview/07-armstrong-number.html) · Markdown below shows each language as a readable code block. <!-- local-preview -->

[Back to Week 1](README.md)

Return whether a non-negative integer equals the sum of each digit raised to its digit count; negatives return false.

**Problem links:** [LeetCode](https://leetcode.com/problems/armstrong-number/) · [GFG](https://www.geeksforgeeks.org/problems/armstrong-numbers2727/1)

## Example 1

**Input:** `isArmstrong(153)`

**Output:** `true`

**Explanation:** 1³ + 5³ + 3³ = 153.

## Example 2

**Input:** `isArmstrong(123)`

**Output:** `false`

**Explanation:** 1³ + 2³ + 3³ = 36, which is not 123.

**Practice scope:** integer inputs with magnitude at most 1,000,000, subject to the tighter factorial/Fibonacci and LCM limits stated above. No fractions or non-finite numbers. All four tabs use the same contract. These limits keep shared Java `int` arithmetic safe.

**Practice first:** Try solving these examples yourself before opening the solutions.

`d` is the decimal digit count and `k` is the number of returned divisors. Complexity assumes fixed-width arithmetic within the stated practice limits.

## Brute Approach

### Approach

Use a string-based digit count, then sum digit powers.

The exponent is the total digit count, not the digit value. Save the original number so that consuming a temporary copy does not lose the value needed for the final comparison.

### Algorithm

1. Reject negative inputs.
2. Get the digit count from the decimal string length.
3. Extract each digit and add digit raised to that count.
4. Compare the sum with the original number.

### Key Points

Reject negative inputs. Compare the sum with the original number.

### Dry Run

Input: `isArmstrong(153)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set digitsText to the decimal text of n | `n=153, digitsText='153'` |
| 2 | Set digits to the length of digitsText | `n=153, digitsText='153', digits=3` |
| 3 | Set temp to n | `n=153, digitsText='153', digits=3, temp=153` |
| 4 | Set total to 0 | `n=153, digitsText='153', digits=3, temp=153, total=0` |
| 5 | Set digit to the remainder of temp divided by 10 | `n=153, digitsText='153', digits=3, temp=153, total=0, digit=3` |
| 6 | Set poweredDigit to (digit) raised to digits | `n=153, digitsText='153', digits=3, temp=153, total=0, digit=3, poweredDigit=27` |
| 7 | Set total to total + poweredDigit | `n=153, digitsText='153', digits=3, temp=153, total=27, digit=3, poweredDigit=27` |
| 8 | Set temp to the integer quotient of temp divided by 10 | `n=153, digitsText='153', digits=3, temp=15, total=27, digit=3, poweredDigit=27` |
| 9 | Set digit to the remainder of temp divided by 10 | `n=153, digitsText='153', digits=3, temp=15, total=27, digit=5, poweredDigit=27` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `true` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static boolean isArmstrong(int n) {
        if (n < 0) {
            return false;
        }
        String digitsText = Integer.toString(n);
        int digits = digitsText.length();
        int temp = n;
        int total = 0;
        while (temp > 0) {
            int digit = temp % 10;
            int poweredDigit = (int) Math.pow(digit, digits);
            total = total + poweredDigit;
            temp = temp / 10;
        }
        return total == n;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.isArmstrong(153));
    }
}
```

#### JavaScript

```javascript
function isArmstrong(n) {
    if (n < 0) {
        return false;
    }
    let digitsText = String(n);
    let digits = digitsText.length;
    let temp = n;
    let total = 0;
    while (temp > 0) {
        let digit = temp % 10;
        let poweredDigit = Math.pow(digit, digits);
        total = total + poweredDigit;
        temp = Math.floor(temp / 10);
    }
    return total == n;
}

// Driver code
console.log(JSON.stringify(isArmstrong(153)));
```

#### TypeScript

```typescript
function isArmstrong(n: number): boolean {
    if (n < 0) {
        return false;
    }
    let digitsText: string = String(n);
    let digits: number = digitsText.length;
    let temp: number = n;
    let total: number = 0;
    while (temp > 0) {
        let digit: number = temp % 10;
        let poweredDigit: number = Math.pow(digit, digits);
        total = total + poweredDigit;
        temp = Math.floor(temp / 10);
    }
    return total == n;
}

// Driver code
console.log(JSON.stringify(isArmstrong(153)));
```

#### Python

```python
def isArmstrong(n: int) -> bool:
    if n < 0:
        return False
    digitsText: str = str(n)
    digits: int = len(digitsText)
    temp: int = n
    total: int = 0
    while temp > 0:
        digit: int = temp % 10
        poweredDigit: int = digit ** digits
        total = total + poweredDigit
        temp = temp // 10
    return total == n

# Driver code
if __name__ == "__main__":
    print(isArmstrong(153))
```

**Output:**

```text
true
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(d).

## Better Approach

### Approach

Count digits with division; make a second arithmetic pass to sum powers.

The exponent is the total digit count, not the digit value. Save the original number so that consuming a temporary copy does not lose the value needed for the final comparison.

### Algorithm

1. Reject negative inputs.
2. Count the digits using repeated division, treating zero as one digit.
3. Start a second pass over the original number.
4. Add each digit raised to the digit count and compare the sum with the original.

### Key Points

Reject negative inputs. Add each digit raised to the digit count and compare the sum with the original.

### Dry Run

Input: `isArmstrong(153)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set temp to n | `n=153, temp=153` |
| 2 | Set digits to 1 | `n=153, temp=153, digits=1` |
| 3 | Set digits to digits + 1 | `n=153, temp=153, digits=2` |
| 4 | Set temp to the integer quotient of temp divided by 10 | `n=153, temp=15, digits=2` |
| 5 | Set digits to digits + 1 | `n=153, temp=15, digits=3` |
| 6 | Set temp to the integer quotient of temp divided by 10 | `n=153, temp=1, digits=3` |
| 7 | Set total to 0 | `n=153, temp=1, digits=3, total=0` |
| 8 | Set temp to n | `n=153, temp=153, digits=3, total=0` |
| 9 | Set digit to the remainder of temp divided by 10 | `n=153, temp=153, digits=3, total=0, digit=3` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `true` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static boolean isArmstrong(int n) {
        if (n < 0) {
            return false;
        }
        int temp = n;
        int digits = 1;
        while (temp >= 10) {
            digits = digits + 1;
            temp = temp / 10;
        }
        int total = 0;
        temp = n;
        while (temp > 0) {
            int digit = temp % 10;
            int poweredDigit = (int) Math.pow(digit, digits);
            total = total + poweredDigit;
            temp = temp / 10;
        }
        return total == n;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.isArmstrong(153));
    }
}
```

#### JavaScript

```javascript
function isArmstrong(n) {
    if (n < 0) {
        return false;
    }
    let temp = n;
    let digits = 1;
    while (temp >= 10) {
        digits = digits + 1;
        temp = Math.floor(temp / 10);
    }
    let total = 0;
    temp = n;
    while (temp > 0) {
        let digit = temp % 10;
        let poweredDigit = Math.pow(digit, digits);
        total = total + poweredDigit;
        temp = Math.floor(temp / 10);
    }
    return total == n;
}

// Driver code
console.log(JSON.stringify(isArmstrong(153)));
```

#### TypeScript

```typescript
function isArmstrong(n: number): boolean {
    if (n < 0) {
        return false;
    }
    let temp: number = n;
    let digits: number = 1;
    while (temp >= 10) {
        digits = digits + 1;
        temp = Math.floor(temp / 10);
    }
    let total: number = 0;
    temp = n;
    while (temp > 0) {
        let digit: number = temp % 10;
        let poweredDigit: number = Math.pow(digit, digits);
        total = total + poweredDigit;
        temp = Math.floor(temp / 10);
    }
    return total == n;
}

// Driver code
console.log(JSON.stringify(isArmstrong(153)));
```

#### Python

```python
def isArmstrong(n: int) -> bool:
    if n < 0:
        return False
    temp: int = n
    digits: int = 1
    while temp >= 10:
        digits = digits + 1
        temp = temp // 10
    total: int = 0
    temp = n
    while temp > 0:
        digit: int = temp % 10
        poweredDigit: int = digit ** digits
        total = total + poweredDigit
        temp = temp // 10
    return total == n

# Driver code
if __name__ == "__main__":
    print(isArmstrong(153))
```

**Output:**

```text
true
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(1).

## Optimal Approach

### Approach

Same constant-space arithmetic solution. Bounds assume fixed-size arithmetic and bounded exponents, as in this practice range; arbitrary-precision power costs are not constant.

The exponent is the total digit count, not the digit value. Save the original number so that consuming a temporary copy does not lose the value needed for the final comparison.

### Algorithm

1. Use the two arithmetic passes from the better approach.
2. Retain only the digit count, current number, and running sum.
3. Return whether the computed sum equals the original number.

### Key Points

Use the two arithmetic passes from the better approach. Return whether the computed sum equals the original number. This uses the same algorithm as the better approach; a distinct improvement is not claimed.

### Dry Run

Input: `isArmstrong(153)`. Follow the algorithm step by step; the operations are independent of programming language.

| Step | Operation | State after the operation |
| --- | --- | --- |
| 1 | Set temp to n | `n=153, temp=153` |
| 2 | Set digits to 1 | `n=153, temp=153, digits=1` |
| 3 | Set digits to digits + 1 | `n=153, temp=153, digits=2` |
| 4 | Set temp to the integer quotient of temp divided by 10 | `n=153, temp=15, digits=2` |
| 5 | Set digits to digits + 1 | `n=153, temp=15, digits=3` |
| 6 | Set temp to the integer quotient of temp divided by 10 | `n=153, temp=1, digits=3` |
| 7 | Set total to 0 | `n=153, temp=1, digits=3, total=0` |
| 8 | Set temp to n | `n=153, temp=153, digits=3, total=0` |
| 9 | Set digit to the remainder of temp divided by 10 | `n=153, temp=153, digits=3, total=0, digit=3` |
| … | Continue the same steps | Intermediate states omitted for readability. |
| Result | Return | `true` |

### Solution

#### Java

```java
import java.util.*;

class Solution {
    public static boolean isArmstrong(int n) {
        if (n < 0) {
            return false;
        }
        int temp = n;
        int digits = 1;
        while (temp >= 10) {
            digits = digits + 1;
            temp = temp / 10;
        }
        int total = 0;
        temp = n;
        while (temp > 0) {
            int digit = temp % 10;
            int poweredDigit = (int) Math.pow(digit, digits);
            total = total + poweredDigit;
            temp = temp / 10;
        }
        return total == n;
    }
}

// Driver code: run Main to see the sample output.
class Main {
    public static void main(String[] args) {
        System.out.println(Solution.isArmstrong(153));
    }
}
```

#### JavaScript

```javascript
function isArmstrong(n) {
    if (n < 0) {
        return false;
    }
    let temp = n;
    let digits = 1;
    while (temp >= 10) {
        digits = digits + 1;
        temp = Math.floor(temp / 10);
    }
    let total = 0;
    temp = n;
    while (temp > 0) {
        let digit = temp % 10;
        let poweredDigit = Math.pow(digit, digits);
        total = total + poweredDigit;
        temp = Math.floor(temp / 10);
    }
    return total == n;
}

// Driver code
console.log(JSON.stringify(isArmstrong(153)));
```

#### TypeScript

```typescript
function isArmstrong(n: number): boolean {
    if (n < 0) {
        return false;
    }
    let temp: number = n;
    let digits: number = 1;
    while (temp >= 10) {
        digits = digits + 1;
        temp = Math.floor(temp / 10);
    }
    let total: number = 0;
    temp = n;
    while (temp > 0) {
        let digit: number = temp % 10;
        let poweredDigit: number = Math.pow(digit, digits);
        total = total + poweredDigit;
        temp = Math.floor(temp / 10);
    }
    return total == n;
}

// Driver code
console.log(JSON.stringify(isArmstrong(153)));
```

#### Python

```python
def isArmstrong(n: int) -> bool:
    if n < 0:
        return False
    temp: int = n
    digits: int = 1
    while temp >= 10:
        digits = digits + 1
        temp = temp // 10
    total: int = 0
    temp = n
    while temp > 0:
        digit: int = temp % 10
        poweredDigit: int = digit ** digits
        total = total + poweredDigit
        temp = temp // 10
    return total == n

# Driver code
if __name__ == "__main__":
    print(isArmstrong(153))
```

**Output:**

```text
true
```

### Complexity Analysis

- **Time Complexity:** O(d).
- **Space Complexity:** O(1).
