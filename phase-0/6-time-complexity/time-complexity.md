
- basic log knowledge: [[logarithm]]

## basic complexity to learn
### 1. Loop update condition and time complexity
* **Addition/Subtraction update (e.g., `i = i + c` or `i = i - c`):**
  * The loop runs approximately **n / c** times, which is **O(n)**.
  * Even if the increment/decrement is more than 1 (like `i += 5`), the complexity remains **O(n)** because the number of steps scales linearly with `n`.
* **Multiplication/Division update (e.g., `i = i * c` or `i = i / c`):**
  * The loop runs approximately **log base c of n** times.
  * The complexity is **O(log n)**.
  * This is because each iteration multiplies/divides by a factor, causing `i` to grow/shrink exponentially rather than linearly.
---

### 2. Harmonic Series sum:
$$
1 + \frac{1}{2} + \frac{1}{3} + \frac{1}{4} + \cdots + \frac{1}{n} \approx \log n
$$
* The sum of the first `n` terms of the harmonic series grows roughly like $\log n$.
* This often appears in analysis of algorithms (like the complexity of certain loops or data structure operations).


## complexity of single for loop, when update is i *= 2 is used.

```cpp
for (int i = 1; i < n; i *= 2) {
    // O(1) work
}
```

---


### Number of iterations:

* Iteration 1: `i = 1`
* Iteration 2: `i = 2`
* Iteration 3: `i = 4`
* Iteration 4: `i = 8`
* ...
* Iteration k: `i = 2^{k-1}`

The loop stops when `i >= n`.

So we want to find the smallest `k` such that:

$$
2^{k-1} \geq n
$$

Taking $\log_2$ on both sides:

$$
k - 1 \geq \log_2 n
$$

$$
k \geq \log_2 n + 1
$$

This means the loop runs approximately $\log_2 n$ times.

---



## what are different types of recurrence relation?
- decreasing: `T(n) = a.T(n-b) + f(n)`
- dividing: `T(n) = a.T(n/b) + f(n)`
	- `a`: number of subproblems.
	- `b`: factor by which subproblems are reduced.
	- `c`: cost of dividing and combining the subproblems(non-recursive part)


## how to find time complexity of recurrence relations?
- [[#what are different types of recurrence relation?]]
### for decreasing function
- based on value of `a`
	- `a < 1`: `O(f(n))`;
	- `a = 1`: `O(n*f(n))`;
	- `a > 1`: `O(a^(n/b)*f(n))`;
### for dividing function
- [[#what are different types of recurrence relation?]]
- based on value of time complexity of both.
- let complexity of `f(n)` be `T2` and that of recursive be `T1`.
- So: `T(n) = T1 + T2`
	- `T1 > T2`: `O(T1)`;
	- `T1 < T2`: `O(T2)`;
	- `T1 = T2`: `O(logn.T1)`;

## comparing different algorithm
- cancel log terms on both side.
- take log on both side.
- place higher values of n

## how to check time complexity, for nested and parallel loops.
- image 1 of [[src/excalidraw/time-complexity]].

## steps to work with loops
- check if the loops are independent or not.
- if independent: simply multiple there individual time complexities.
- else: find number of iteration for each iteration of outer most loop, and then add all iterations of the inner most loop.
	- it will either be AP, GP or HP.
	- for them, apply formula, for infinite series, it will be easier for calculation.




## sample questions
### 2
```cpp
for(int i = 0; i < n; i++) {
	for(int i = 0; i < m; i++) {
		count++;
	}
}

for(int i = 0; i < n; i++) {
	for(int i = 0; i < n; i++) {
		count++;
	}
}

```

- solution: image 2 of [[src/excalidraw/time-complexity]].

### 3
```cpp
for(int i = n; i > 0; i/=2) {
	for(int j = 0; j < i; j++) {
		count++;
	}
}


```

- solution: image 3 of [[src/excalidraw/time-complexity]].


### 5
```cpp
for(int i = 0; i < n; i++) {
	for(int j = i+1; j < n; j++) {
		count++;
	}
}
```
- solution: image 5 of [[src/excalidraw/time-complexity]].

### 6
```cpp
int power(int a, int b) {
	if(!b) return 1;
	int temp = power(a,b/2) * power(a,b/2);
	if(b%2 == 1) temp *= a;
	return temp
}
```
- solution: image 6 of [[src/excalidraw/time-complexity]].


### 7
```cpp
for(int i = 1; i <= N; i++) {
	for(int j = 1; j<=i; j*=2) {
		count++;
	}
}
```
- solution: image 7 of [[src/excalidraw/time-complexity]].


### 8
```cpp
for(int i = 1; i <= N; i++) {
	for(int j = 1; j<=N; j+=i) {
		count++;
	}
}
```
- solution: image 8 of [[src/excalidraw/time-complexity]].


## compare time complexity of following functions
### compare `( n ^ (sqrt(n)) )` and `(n^logn)`
- solution: image 9 of [[src/excalidraw/time-complexity]].
### compare `n` and `(logn)^100`
- solution: image 10 of [[src/excalidraw/time-complexity]].

## what is safe value for time complexity?
- for a test suite: it is `5*10^7` to `10^8`.
- This is an estimated upper bound on the number of simple operations a CPU can handle in about 1 second in a competitive programming environment.

## what should be time complexity for different value of n?
- The given values are estimated for 1 second time limits; adjust accordingly for different time constraints.
- below are for n <=
___
* 10: factorial: O(n!), O(n^7)
* 20: exponential: O(2^n)

* 80: O(n^5)
* 400: O(n^4)
* 7500: O(n^3)

* 10^5: O(sqrt(n).n)
* 10^6: O(logn.n)
* 10^7: O(n)

* 10^12: O(n.logn)
* 10^14: O(sqrt(n))
* 10^18: O(logn.logn), O(1)

## NP hard problem
- NP-hard (Non-deterministic Polynomial-time hard) refers to a class of problems that are at least as hard as the hardest problems in NP (Nondeterministic Polynomial time).
- They’re at least as tricky as the hardest problems that computers can check quickly, but no one knows a quick way to solve them yet. 
- Informally, these problems are so difficult that no known polynomial-time algorithm can solve them (and it’s widely believed none exists).

| Concept                               | Informal Explanation                                                 |
| ------------------------------------- | -------------------------------------------------------------------- |
| Polynomial Time (P)                   | Problems that can be solved quickly (in polynomial time)             |
| Nondeterministic Polynomial Time (NP) | Problems where solutions can be checked quickly (in polynomial time) |


## How to calculate space complexity?

| Step                | What to consider                        |
| ------------------- | --------------------------------------- |
| Variables           | Fixed-size → O(1)                       |
| Data structures     | Arrays, lists growing with input → O(n) |
| Recursion stack     | Depth of recursion → O(depth)           |
| Input memory        | Not counted                             |
| Express final space | Largest term in Big-O notation          |


## therotical analysis of time complexity, explain sample example too.
- solution: image 11 of [[src/excalidraw/time-complexity]].

## doubt
- vivek told, below time complexity to be O(n^2), but it seems to be O(n)
```cpp
int i = 0;
int ans = 0;

while(i<N) {
    while(i<N && arr[i] != v) i++;
    if(i<N) {
        ans++;
        i++;
    }
}
```



## pending

