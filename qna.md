# Date : 7th. Dec 2025
## Power of TWo
Problem : Give a positive integer 'n', determine if the number is a power of 2 or not.

Approach : An integer is a power of two if there exists an integer 'x' such that 'n' === 2(pow x)

```js
function isPowerofTwo(n){
  if( n < 1) { return false; }
  if(n === 2) { return true; }
  if(n%2 === 0){
    isPowerofTwo(n/2)
  } else {
    return false;
  }
  return true;
}

function isPowerOFTwo2(n){
  if(n < 1) { return false; }
  while(n > 1){
    if(n%2 !== 0) { return false}
    n = n/2
  }
  return true
}

// console.log(isPowerofTwo(2))
console.log(isPowerOFTwo2(5))
```

---

## 📝 5 Practice Questions on Power of Two

### 1. Basic Check
Write a function that determines whether a given integer `n` is a power of two.

*Example:*  
- Input: `16` → Output: `true`  
- Input: `18` → Output: `false`

**Solution**:
```js
function isPowerofTwobitwise(n){
    if (n < 1){ return false }
    return (n & (n-1)) === 0
}

```

---

### 2. Next Power of Two
Given an integer `n`, return the **next power of two greater than or equal to `n`**.

*Example:*  
- Input: `5` → Output: `8`  
- Input: `16` → Output: `16`

**Solution**:
```js
function isNextPowerOfTwo(n){
  while((n & (n -1)) !== 0){
    n++
  }
  return n;
}
// - Input: `5` → Output: `8` 
// - Input: `9` → Output: `16`
console.log(isNextPowerOfTwo(9))

// **Optimal Solution**
function nextPowerOfTwo(n){
  if(n < 1) return 1;
  // Use Math.log2 to find exponent, then round up
  return Math.pow(2, Math.ceil(Math.log2(n)));
}

// ⏱ Complexity
// - Time: O(1)
// - Space: O(1)
// - Much faster than incrementing n in a loop.

```
---

### 3. Count Powers of Two in Range
Write a function that counts how many numbers between `1` and `n` are powers of two.

*Example:*  
- Input: `20` → Output: `4` (numbers are 1, 2, 4, 8, 16)

**Solution**:
```js
function CountPowerOfTwo(n){
  if(n < 1) { return false }
  else {
    const results = [];
    for ( let i = 1; i < n; i++){
      if((i & (i-1)) === 0){
        results.push(i)
      }
    }
    return results;
  }  
}
// - Input: `20` or '30' → Output: `4` (numbers are 1, 2, 4, 8, 16)
console.log(CountPowerOfTwo(30))
// Big(o) - n

// Optimal solution
function countPowersOfTwo(n){
  if(n < 1) return 0;
  // The count is simply floor(log2(n)) + 1
  return Math.floor(Math.log2(n)) + 1;
}
// ⏱ Complexity
// - Time: O(1)
// - Space: O(1)
// - No need to loop through all numbers — just use logarithms.


```

---

### 4. Largest Power of Two ≤ n
Given an integer `n`, return the **largest power of two less than or equal to `n`**.

*Example:*  
- Input: `19` → Output: `16`  
- Input: `64` → Output: `64`

**Solution**:
```js
function LargestPowrOfTwo(n){
  if(n < 1) { return 0} else {
  while((n & (n-1)) !==0){
    n--;
  }
  return n;
  }
}

console.log(LargestPowrOfTwo(30))

// Optimal solution
function largestPowerOfTwo(n){
  if(n < 1) return 0;
  // Use floor(log2(n)) to get exponent
  return Math.pow(2, Math.floor(Math.log2(n)));
}

// ⏱ Complexity
// - Time: O(1)
// - Space: O(1)
// - Much faster than decrementing until you hit a power of two.


```
---

### 5. Subset Sum with Powers of Two
Given an integer `n`, determine if it can be expressed as the sum of **distinct powers of two**.  
(Hint: This is equivalent to checking if the binary representation of `n` has no repeated powers — basically, every number can be expressed uniquely in binary.)

*Example:*  
- Input: `10` → Output: `true` (10 = 8 + 2)  
- Input: `7` → Output: `true` (7 = 4 + 2 + 1)  
- Input: `0` → Output: `false`

**Solution**:
👉 Actually, every positive integer can be expressed uniquely as a sum of distinct powers of two (this is exactly what binary representation means).
So the only tricky case is n <= 0.

```js
function subsetSumPowerOfTwo(n){
  if(n <= 0) return false;
  // Every positive integer has a unique binary representation
  // which is a sum of distinct powers of two.
  return true;
}

console.log(subsetSumPowerOfTwo(10)) // true
console.log(subsetSumPowerOfTwo(7))  // true
console.log(subsetSumPowerOfTwo(0))  // false

```

🔎 Explanation
- Binary representation of n directly shows which powers of two sum to it.
Example:
- 10 = 1010₂ = 8 + 2
- 7 = 0111₂ = 4 + 2 + 1
- Therefore, all positive integers are valid.
- Time Complexity: O(1).
- Space Complexity: O(1).

---

## Recursive
### 🔹 What is Factorial?
The factorial of a number `n` (written as `n!`) is the product of all positive integers less than or equal to `n`.

\[
n! = n \cdot (n-1) \cdot (n-2) \cdot \dots \cdot 1
\]

Special case:
\[
0! = 1
\]

---

### 🔹 Recursive Definition
Factorial can be defined recursively as:

\[
n! =
\begin{cases}
1 & \text{if } n = 0 \text{ or } n = 1 \\
n \cdot (n-1)! & \text{if } n > 1
\end{cases}
\]

---
### Factorial soluiton with loop
```js
function factorial(n){
  // if(n < 0){ return 1}
  if(n < 2 || n === 0){
    return 1;
  }
  let fact = 1;
  for (let i = 2; i <=n; i++){
    fact = fact * i;
  }
  return fact;
}
console.log(factorial(6)) // 720
```

### 🔹 Recursive Function in JavaScript
```js
function factorial(n) {
  if (n === 0 || n === 1) {
    return 1; // base case
  }
  return n * factorial(n - 1); // recursive case
}

console.log(factorial(5)); // Output: 120
```

---

### 🔹 Example Walkthrough: factorial(5)

Let’s trace it step by step:

1. `factorial(5)`  
   → `5 * factorial(4)`

2. `factorial(4)`  
   → `4 * factorial(3)`

3. `factorial(3)`  
   → `3 * factorial(2)`

4. `factorial(2)`  
   → `2 * factorial(1)`

5. `factorial(1)`  
   → returns `1` (base case)

Now substitute back:

\[
factorial(5) = 5 \cdot (4 \cdot (3 \cdot (2 \cdot 1)))
\]

\[
= 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 120
\]

---

### 🔹 Complexity
- **Time Complexity:** O(n) → because it makes `n` recursive calls.  
- **Space Complexity:** O(n) → due to the recursion stack.

---

## 🔹 What is the Fibonacci Sequence?
The Fibonacci sequence is a series of numbers where each number is the sum of the two preceding ones.

\[
F(n) = F(n-1) + F(n-2)
\]

Starting values (base cases):
\[
F(0) = 0, \quad F(1) = 1
\]

So the sequence looks like:
\[
0, 1, 1, 2, 3, 5, 8, 13, 21, \dots
\]

---

## 🔹 Recursive Definition
\[
F(n) =
\begin{cases}
0 & \text{if } n = 0 \\
1 & \text{if } n = 1 \\
F(n-1) + F(n-2) & \text{if } n > 1
\end{cases}
\]

---
### 🔹 Solution via Loop Function 
```js
function Fibonacci(n){
  let seq = [0, 1]
  for (let i = 2; i< n; i++){
    seq.push(seq[i-1]+seq[i-2])
  }
  return seq;
}

console.log(Fibonacci(10)) // (10) [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

### 🔹 Recursive Function in JavaScript
```js
function fibonacci(n) {
  if (n === 0) return 0;   // base case
  if (n === 1) return 1;   // base case
  return fibonacci(n - 1) + fibonacci(n - 2); // recursive case
}

console.log(fibonacci(5)); // Output: 5
console.log(fibonacci(7)); // Output: 13
```
### fibonacci sequence (array) via recursive
```js

function recursiveFibnacciArr(n){
  // F(n) = F(n-1) + F(n-2)
  let sequence = [0, 1];
  if( n < 2){
    return sequence;
  }
  let i = 2;
  while(i < n) {
    sequence.push(recursiveFibnacci(i-1) + recursiveFibnacci(i-2))
    i++
  }
  return sequence;
}

console.log(recursiveFibnacciArr(5)) // (5) [0, 1, 1, 2, 3]
```


### Optimized Memoized Fibonacci in JavaScript
```js
function fibonacciMemo(n, memo = {}) {
  if (n === 0) return 0;
  if (n === 1) return 1;

  // If already computed, return from memo
  if (memo[n]) return memo[n];

  // Otherwise compute and store in memo
  memo[n] = fibonacciMemo(n - 1, memo) + fibonacciMemo(n - 2, memo);
  return memo[n];
}

console.log(fibonacciMemo(5));  // Output: 5
console.log(fibonacciMemo(10)); // Output: 55
console.log(fibonacciMemo(40)); // Output: 102334155

```
---

### 🔹 Example Walkthrough: fibonacci(5)

1. `fibonacci(5)`  
   → `fibonacci(4) + fibonacci(3)`

2. `fibonacci(4)`  
   → `fibonacci(3) + fibonacci(2)`

3. `fibonacci(3)`  
   → `fibonacci(2) + fibonacci(1)`

4. `fibonacci(2)`  
   → `fibonacci(1) + fibonacci(0)`  
   → `1 + 0 = 1`

Now substitute back:

- `fibonacci(3) = 1 + 1 = 2`  
- `fibonacci(4) = 2 + 1 = 3`  
- `fibonacci(5) = 3 + 2 = 5`

✅ Result: `5`

---

### 🔹 Complexity
- **Time Complexity:** O(2^n) → because each call branches into two more calls.  
- **Space Complexity:** O(n) → due to recursion stack depth.  

⚡ Recursive Fibonacci is elegant but inefficient for large `n`.  
👉 Optimizations include **memoization** or **iterative approach** (O(n)).

---

## Prime Numbers

```js
function isPrime(n){
  let divisibleby = 1;
  if ( n < 2) { return false}
  for (let i = 2; i < n; i++){
    if(n%i === 0){
      divisibleby = i;
      return {"divisibleby" : divisibleby, "condition" : false}
    }
  }
  return {"divisibleby" : divisibleby, "condition" : true}
}

console.log(isPrime(133)) // (2) {divisibleby: 7, condition: false}
console.log(isPrime(5)) // {divisibleby: 1, condition: true}

// Optimal solution

function isPrime(n) {
  if (n <= 1) return false;   // not prime
  if (n === 2) return true;   // 2 is prime
  if (n % 2 === 0) return false; // even numbers > 2 are not prime

  // check divisibility up to sqrt(n)
  for (let i = 3; i <= Math.sqrt(n); i += 2) {
    if (n % i === 0) return false;
  }
  return true;
}

console.log(isPrime(133)) // false

// 🔹 Complexity
// - Time Complexity: O(√n) → because we only check up to the square root.
// - Space Complexity: O(1) → no extra memory used.

```

👉 So prime numbers are the building blocks of integers, and efficient checking is crucial in algorithms, cryptography, and number theory.
Would you like me to also show you how to generate all prime numbers up to n using the Sieve of Eratosthenes (much faster for ranges)?