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

⚖️ Efficiency Summary
|  |  |  |  |  | 
|  |  |  |  |  | 
|  |  |  |  |  | 
|  |  |  |  |  | 
|  |  |  |  |  | 
|  |  |  |  |  | 



👉 Shiv, you’ve nailed the bitwise trick in Q1 and Q5. For Q2–Q4, your solutions work but can be optimized using logarithms or bit shifts.
Would you like me to rewrite Q2–Q4 in their optimal O(1) or O(log n) forms so you can compare them side by side with your current versions?


---
