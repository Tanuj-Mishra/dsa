
## 🔢 **General Knowledge of Logarithms**

A **logarithm** answers the question:
> "To what exponent must a base be raised, to produce a given number?"

### 💡 Definition
If
$$
b^x = y
$$
then
$$
\log_b(y) = x
$$

- **b** = base (e.g., 10, 2, e)
- **x** = exponent
- **y** = result

---

## ✴️ Common Bases
- **log₁₀** → called the **common logarithm**
- **log₂** → often used in **computer science**
- **ln(x)** → natural log, where base = **e ≈ 2.718**

---

## 🧮 Standard Logarithm Values

| x    | log₁₀(x) | log₂(x) |
| ---- | -------- | ------- |
| 0.01 | -2       | —       |
| 0.1  | -1       | —       |
| 0.25 | —        | -2      |
| 0.5  | —        | -1      |
| 1    | 0        | 0       |
| 2    | 0.3010   | 1       |
| 3    | 0.4771   | 1.58496 |
| 5    | 0.6990   | 2.32193 |
| 7    | 0.8451   | —       |
| 8    | —        | 3       |
| 10   | 1        | 3.32193 |
| 16   | —        | 4       |
| 100  | 2        | —       |
| 1000 | 3        | —       |

---

## 🛠️ Useful Log Properties

1. **Product Rule**
$$
\log_b(xy) = \log_b(x) + \log_b(y)
$$

2. **Quotient Rule**
$$
\log_b\left(\frac{x}{y}\right) = \log_b(x) - \log_b(y)
$$

3. **Power Rule**
$$
\log_b(x^n) = n \cdot \log_b(x)
$$

4. **Change of Base Formula**
$$
\log_b(x) = \frac{\log_k(x)}{\log_k(b)} \quad \text{(for any base } k)
$$

For example:
$$
\log_2(10) = \frac{\log_{10}(10)}{\log_{10}(2)} \approx \frac{1}{0.3010} \approx 3.32
$$

---
