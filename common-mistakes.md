# 🔍 Common C++ Mistakes Made by Students

When learning or using C++ for problem-solving, especially in competitive programming, it's easy to fall into traps that affect performance or correctness. Below are some common pitfalls with examples and suggested fixes.

---

### 1. ❌ Not Using `long long` for Large Values

**Mistake:** Overflow by using `int` for large values.

```cpp
int result = 2147483647 * 2; // Overflow!
```

**Fix:**

```cpp
long long result = 2147483647LL * 2; // Safe
```

---

### 2. ❌ Array Out-of-Bounds Access

**Mistake:** Incorrect array sizing or accessing out-of-bound indices.

```cpp
int arr[10];
arr[10] = 5; // Invalid: index 10 is out of bounds (0-9)
```

**Fix:**

```cpp
int arr[11];
arr[10] = 5; // Now valid
```

---

### 3. ❌ Incorrect Loop Boundaries

**Mistake:** Using 1-based loops for 0-based arrays.

```cpp
int arr[5];
for (int i = 1; i <= 5; i++) {
    arr[i] = i; // arr[5] is out of bounds
}
```

**Fix:**

```cpp
for (int i = 0; i < 5; i++) {
    arr[i] = i;
}
```

---

### 4. ❌ Missing Modulo at Intermediate Steps

**Mistake:** Overflow or incorrect results when using modulo arithmetic.

```cpp
int result = (a * b) + c; // Might overflow
```

**Fix:**

```cpp
int result = ((1LL * a * b) % MOD + c) % MOD;
```

---

### 5. ❌ Wrong Input/Output Data Types

**Mistake:** Using `int` for input when values exceed its range.

**Fix:**
Always read constraints and use `long long`, `double`, or appropriate types as needed.

```cpp
long long n;
cin >> n;
```

---

### 6. ❌ Slow I/O: Using `endl` and Not Using Fast IO

**Mistake:**

```cpp
cout << x << endl; // flushes every time: slow
```

**Fix:**

```cpp
ios_base::sync_with_stdio(false);
cin.tie(NULL);
cout << x << '\n'; // much faster
```

---

### 7. ❌ Not Resetting Globals Between Test Cases

**Mistake:** Carrying over stale data in global variables.

**Fix:**
Manually reset or reinitialize global variables/vectors inside the test case loop.

---

### 8. ❌ Overusing `memset` for Large Arrays

**Mistake:** Using `memset()` in tight loops with large arrays.

**Fix:**
Prefer:

```cpp
fill(arr, arr + n, 0); // safer for int arrays
```

Or for vectors:

```cpp
vector<int> v(n, 0);
```

---

### 9. ❌ Accessing Vector Elements Without Resizing

**Mistake:**

```cpp
vector<int> v;
v[10] = 42; // Undefined behavior
```

**Fix:**

```cpp
vector<int> v(11);
v[10] = 42;
```

Or better yet, use `.push_back()` or `.at()` when applicable.

---

### 10. ❌ Using `pow()` for Integer Exponents

**Mistake:**

```cpp
int res = pow(2, 30); // returns double, may not be exact
```

**Fix:** Use integer exponentiation:

```cpp
long long fast_pow(int base, int exp) {
    long long res = 1;
    while (exp > 0) {
        if (exp % 2) res *= base;
        base *= base;
        exp /= 2;
    }
    return res;
}
```

---

### ✅ Bonus Tips

#### 11. **Uninitialized Variables**

C++ does **not** initialize local variables to zero by default.

**Mistake:**

```cpp
int x;
cout << x; // Garbage value
```

**Fix:**

```cpp
int x = 0;
```

---

#### 12. **Misunderstanding Signed vs Unsigned**

Mixing signed and unsigned types can lead to subtle bugs.

**Mistake:**

```cpp
unsigned int x = 0;
if (x - 1 < 0) // Always false: wraps around!
```

**Fix:**
Avoid mixing signed and unsigned unless necessary.

---

#### 13. **Use of `auto` with Care**

`auto` deduces the type, but sometimes not what you expect.

**Mistake:**

```cpp
auto x = 1e9; // double, not int
```

**Fix:**

```cpp
auto x = 1000000000LL; // explicitly long long
```

---

Would you like a printable or shareable version of this guide (PDF or markdown)?
