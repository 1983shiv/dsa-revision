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

```
---

### 5. Subset Sum with Powers of Two
Given an integer `n`, determine if it can be expressed as the sum of **distinct powers of two**.  
(Hint: This is equivalent to checking if the binary representation of `n` has no repeated powers — basically, every number can be expressed uniquely in binary.)

*Example:*  
- Input: `10` → Output: `true` (10 = 8 + 2)  
- Input: `7` → Output: `true` (7 = 4 + 2 + 1)  
- Input: `0` → Output: `false`

---

⚖️ Once you provide your **JS solutions**, I’ll break down:
- **Time Complexity** (Big-O notation)  
- **Space Complexity** (stack/loop usage, memory efficiency)  
- Whether your approach is **optimal** or if there’s a faster alternative (like bitwise tricks).

---

Would you like me to also sprinkle in a **bonus bitwise-only version** for each question after you solve them, so you can compare your loop/recursion approach with the most efficient one?
