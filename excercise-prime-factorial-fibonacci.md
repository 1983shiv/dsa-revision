# 🧮 Prime Numbers (9 Problems)

### Easy (4)
1. **Check Prime**  
   Determine if a given integer `n` is prime.  
   *Example:* Input: `19` → Output: `true`.
```js
function isPrimetwo(n){
  if (n < 2) { return false }
  for (let i=2; i< n; i++){
    if(n%i===0){
      return false
    }
  }
  return true
}

```

2. **Count Primes Less Than n**  
   Count how many prime numbers are less than `n`.  
   *Example:* Input: `10` → Output: `4` (2, 3, 5, 7).

3. **List Primes up to n**  
   Return all prime numbers up to `n`.  
   *Example:* Input: `20` → Output: `[2,3,5,7,11,13,17,19]`.

4. **Sum of Primes up to n**  
   Compute the sum of all prime numbers ≤ `n`.  
   *Example:* Input: `10` → Output: `17`.

---

### Medium (4)
5. **Nth Prime Number**  
   Find the `n`th prime number.  
   *Example:* Input: `n=6` → Output: `13`.

6. **Prime Factorization**  
   Return all prime factors of a given number `n`.  
   *Example:* Input: `84` → Output: `[2,2,3,7]`.

7. **Twin Primes in Range**  
   Find all pairs of twin primes (primes differing by 2) up to `n`.  
   *Example:* Input: `20` → Output: `[(3,5),(5,7),(11,13),(17,19)]`.

8. **Largest Prime ≤ n**  
   Find the largest prime number less than or equal to `n`.  
   *Example:* Input: `30` → Output: `29`.

---

### Hard (1)
9. **Segmented Sieve for Large Range**  
   Given `L` and `R` (up to 10^9), print all primes in that range.  
   *Example:* Input: `L=10, R=30` → Output: `[11,13,17,19,23,29]`.

---

# 🌀 Fibonacci Sequence (9 Problems)

### Easy (4)
1. **Nth Fibonacci Number**  
   Return the `n`th Fibonacci number.  
   *Example:* Input: `n=7` → Output: `13`.

2. **Fibonacci Series up to n**  
   Print all Fibonacci numbers up to `n`.  
   *Example:* Input: `n=20` → Output: `[0,1,1,2,3,5,8,13]`.

3. **Check Fibonacci Number**  
   Determine if a given number `x` is a Fibonacci number.  
   *Example:* Input: `21` → Output: `true`.

4. **Sum of First n Fibonacci Numbers**  
   Compute the sum of the first `n` Fibonacci numbers.  
   *Example:* Input: `n=5` → Output: `12`.

---

### Medium (4)
5. **Fibonacci Modulo m**  
   Compute `F(n) % m`.  
   *Example:* Input: `n=10, m=7` → Output: `6`.

6. **Fibonacci Using Memoization**  
   Implement recursive Fibonacci with memoization for efficiency.  
   *Example:* Input: `n=40` → Output: `102334155`.

7. **Fibonacci Using Iterative DP**  
   Compute Fibonacci using bottom-up dynamic programming.  
   *Example:* Input: `n=20` → Output: `6765`.

8. **Fibonacci Sum of Even Terms ≤ n**  
   Find the sum of all even Fibonacci numbers ≤ `n`.  
   *Example:* Input: `n=100` → Output: `44` (2+8+34).

---

### Hard (1)
9. **Matrix Exponentiation Fibonacci**  
   Compute the `n`th Fibonacci number using matrix exponentiation (O(log n)).  
   *Example:* Input: `n=50` → Output: `12586269025`.

---

# ✨ Factorial (9 Problems)

### Easy (4)
1. **Factorial of n**  
   Compute `n!`.  
   *Example:* Input: `n=5` → Output: `120`.

2. **Trailing Zeros in Factorial**  
   Count trailing zeros in `n!`.  
   *Example:* Input: `n=10` → Output: `2`.

3. **Sum of Digits in Factorial**  
   Find the sum of digits of `n!`.  
   *Example:* Input: `n=5` → Output: `3` (120 → 1+2+0).

4. **Check if Factorial is Prime**  
   Determine if `n! + 1` is prime (Wilson’s theorem inspired).  
   *Example:* Input: `n=4` → Output: `true` (4!+1=25 → not prime).

---

### Medium (4)
5. **Large Factorial (BigInt)**  
   Compute factorial for very large `n` (e.g., 1000), return as string.  
   *Example:* Input: `n=20` → Output: `"2432902008176640000"`.

6. **Factorial Modulo m**  
   Compute `n! % m`.  
   *Example:* Input: `n=10, m=7` → Output: `6`.

7. **Factorial Digit Count**  
   Find the number of digits in `n!`.  
   *Example:* Input: `n=10` → Output: `7` (3628800).

8. **Factorial Sum of Primes**  
   Compute the sum of prime factors of `n!`.  
   *Example:* Input: `n=6` → Output: `10` (2+3+5).

---

### Hard (1)
9. **Factorial Inverse Modulo Prime**  
   Given `n` and prime `p`, compute modular inverse of `n! % p`.  
   *Example:* Input: `n=5, p=7` → Output: `3`.

---

## ⚖️ Summary
- **Prime Numbers:** 9 problems (4 easy, 4 medium, 1 hard).  
- **Fibonacci:** 9 problems (4 easy, 4 medium, 1 hard).  
- **Factorial:** 9 problems (4 easy, 4 medium, 1 hard).  

That’s **27 practice problems** in total — a full DSA workout across three foundational topics.

### ⏱ Suggested Timing per Difficulty
- Easy problems (4 per topic) → 15–20 minutes each
- Goal: Write clean code, handle edge cases, and test quickly.

- Medium problems (4 per topic) → 30–40 minutes each
- Goal: Think through the algorithm, optimize, and write efficient code.

- Hard problems (1 per topic) → 60–90 minutes
- Goal: Break problem into subproblems, test multiple approaches, and refine.
👉 Total practice time per topic (9 problems): ~6–7 hours if you go straight through.

🎯 How to Use a Timer
- Pick a problem → Start a timer for the suggested duration.
- Code without distractions → Focus on solving within the time limit.
- Stop when timer ends → Even if incomplete, review what you wrote.
- After solving → Spend 5–10 minutes analyzing efficiency (time/space complexity).
This builds both speed and accuracy.

⚡ Quick Practice Strategy
- Warm-up: Do 2 Easy problems back-to-back (30–40 minutes).
- Mid-session: Tackle 1 Medium problem (30–40 minutes).
- End-session: Review solutions and complexity analysis (15 minutes).
Repeat this cycle daily, and you’ll see your solving speed improve dramatically.

---
