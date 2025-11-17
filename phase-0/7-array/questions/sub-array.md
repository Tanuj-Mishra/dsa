- question: [[maximum-subarray]]


## 📊 Understanding Subarrays with Visual Bars

We're working with the array:

```
arr = [1, 6, 3, 7]
```

We'll visualize each **subarray** by placing:

* A **left bar `|`** at the **start index**
* A **right bar `|`** at the **end + 1 index**

---

## 🧮 Total Number of Subarrays

For an array of length `n`, the number of possible **contiguous subarrays** is given by the formula:

### 🔢 Formula:

$$
\text{Total subarrays} = \frac{n(n + 1)}{2}
$$

### 📘 Explanation:

Each element in the array can be the **start** of multiple subarrays:

* Index `0` can start `n` subarrays
* Index `1` can start `n-1` subarrays
* Index `2` can start `n-2` subarrays
* ...
* Index `n-1` can start `1` subarray

So:

$$
\text{Total} = n + (n-1) + (n-2) + \ldots + 1 = \frac{n(n+1)}{2}
$$

### ✅ Example with `n = 4`:

$$
\frac{4 \cdot (4+1)}{2} = \frac{20}{2} = 10 \text{ subarrays}
$$

---

## 🔍 Visualizing All 10 Subarrays with Bars

We'll now show each subarray using bars to highlight the boundaries.

---

### Subarrays Starting at Index `0`:

1. `[0,0] → [1]`

```
|1| 6  3  7
```

2. `[0,1] → [1, 6]`

```
|1 6| 3  7
```

3. `[0,2] → [1, 6, 3]`

```
|1 6 3| 7
```

4. `[0,3] → [1, 6, 3, 7]`

```
|1 6 3 7|
```

---

### Subarrays Starting at Index `1`:

5. `[1,1] → [6]`

```
1 |6| 3  7
```

6. `[1,2] → [6, 3]`

```
1 |6 3| 7
```

7. `[1,3] → [6, 3, 7]`

```
1 |6 3 7|
```

---

### Subarrays Starting at Index `2`:

8. `[2,2] → [3]`

```
1 6 |3| 7
```

9. `[2,3] → [3, 7]`

```
1 6 |3 7|
```

---

### Subarray Starting at Index `3`:

10. `[3,3] → [7]`

```
1 6 3 |7|
```

---

## ✅ Summary

* **Total elements (`n`)**: 4
* **Total subarrays**: $\frac{4(4+1)}{2} = 10$
* **Each subarray is defined by a pair of indices `[i, j]` where `0 ≤ i ≤ j < n`**
* **Bars** visually show the start and end+1 of each subarray slice




