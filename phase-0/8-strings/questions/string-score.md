* https://maang.in/problems/String-Score-1199

## use below if above link doesn work

### **Problem Description**

You are given:

* An integer `N` — the length of the string `S`.
* A string `S` of length `N` containing only **5 distinct uppercase characters**: `V`, `W`, `X`, `Y`, `Z`.

Each character in the string affects a **score**, starting from **0**, based on the following rules (processed **left to right**):

#### **Character Actions**

* `V`: Adds **5** points to the score.
* `W`: Adds **2** points to the score.
* `X`: **Removes** the **next** character from the string.
* `Y`: **Moves** the **next** character to the **end** of the string.
* `Z`:

  * If the **next** character is `V`, **divide** the current score by **5**.
  * If the **next** character is `W`, **divide** the current score by **2**.
  * In both cases, the next character is **removed** from the string.
  * If the next character is neither `V` nor `W`, do nothing.

> **Note:** If the last character in the string is `X`, `Y`, or `Z`, ignore their operations since they have no next character to act upon.

---

### **Input Format**

* First line: An integer `N` (1 ≤ N ≤ 10⁶) — length of the string.
* Second line: A string `S` of length `N` consisting only of the characters `V`, `W`, `X`, `Y`, `Z`.

---

### **Output Format**

* Print the final **score** after processing the entire string from left to right.

---

### **Constraints**

* 1 ≤ N ≤ 10⁶
* String `S` contains only the characters: `V`, `W`, `X`, `Y`, `Z`

---

### **Sample Input 1**

```
5
VYWZW
```

### **Sample Output 1**

```
4
```

---

### **Sample Input 2**

```
5
VVVVW
```

### **Sample Output 2**

```
22
```

---

### **Sample Input 3**

```
6
WZYVXW
```

### **Sample Output 3**

```
7
```

---

### **Explanation for Sample Input 1**

Input: `VYWZW`
Initial score = 0

1. `V`: Add 5 → score = 5
2. `Y`: Move next character `W` to end → string becomes `VYZWW`
3. `Z`: Next is `W` → divide score by 2 → score = 2, remove `W` → string becomes `VYZW`
4. `W`: Add 2 → score = 4

Final score: **4**

---

Let me know if you'd like a solution implementation as well!


## ✅ **Approach-1:**

### code
```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define endl '\n'


void solve()
{
    int n;
    cin>>n;
    string str;
    cin>>str;
    int score = 0;

    for(int i = 0; i < str.length(); i++) { // str.length() because string is dynamic

        if(str[i] == 'V') {
            score += 5;
        }
        else if(str[i] == 'W') {
            score += 2;
        }
        else if(str[i] == 'X' && i!=str.length()-1) {
            str = str.substr(0,i+1) + str.substr(i+2);
        }
        else if(str[i] == 'Y' && i!=str.length()-1) {
            str = str.substr(0,i+1) + str.substr(i+2) + str[i+1];
        }
        else if(str[i] == 'Z' && i!=str.length()-1 && (str[i+1] == 'V' || str[i+1] == 'W')){
            char nextChar = str[i+1];
            if(nextChar == 'V') {
                score /= 5;
            }
            else {
                score /= 2;
            }
            str = str.substr(0,i+1) + str.substr(i+2);
        }

    }

    cout<<score<<endl;
}



signed main(){
    ios_base::sync_with_stdio();
    cin.tie(0); cout.tie(0);
    int t=1;
    // cin>>t;
    while(t--) solve();
    return 0;
}
```

### 🔍 **Solution Approach:**

* Reads the input string and processes it **character by character from left to right**.
* The string `str` is **dynamically updated** whenever operations `X`, `Y`, or `Z` are applied:

  * **`V`**: Adds 5 to the score.
  * **`W`**: Adds 2 to the score.
  * **`X`**: Removes the next character using string slicing.
  * **`Y`**: Moves the next character to the end using slicing and concatenation.
  * **`Z`**: If the next character is `V` or `W`, divides the score and removes that character from the string.

⚠️ The string is being **rebuilt repeatedly** using `substr()` in each mutation, which leads to **O(N)** overhead for each such mutation.

---

### ⏱ **Time Complexity:**

* Worst-case: **`O(N^2)`**

  * Because each string mutation (with `substr`) takes `O(N)` time and this can happen up to `O(N)` times in the loop.
  * Especially problematic with many `X`, `Y`, `Z` operations.

---

### 🧠 **Space Complexity:**

* **`O(N)`**

  * Due to string copy operations in slicing and concatenation (`str = str.substr(...)`).
  * No additional data structures used.

---

## ✅ **Approach-2:**

### code
```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define endl '\n'


void solve()
{
    int n;
    cin>>n;
    string str;
    cin>>str;
    int score = 0;

    for(int i = 0; i < str.length(); i++) { // str.length() because string is dynamic

        if(str[i] == 'V') {
            score += 5;
        }
        else if(str[i] == 'W') {
            score += 2;
        }
        else if(str[i] == 'X' && i!=str.length()-1) {
            i++;
        }
        else if(str[i] == 'Y' && i!=str.length()-1) {
            str += str[i+1];
            i++;
        }
        else if(str[i] == 'Z' && i!=str.length()-1 && (str[i+1] == 'V' || str[i+1] == 'W')){
            char nextChar = str[i+1];
            if(nextChar == 'V') {
                score /= 5;
            }
            else {
                score /= 2;
            }
            i++;
        }

    }

    cout<<score<<endl;
}



signed main(){
    ios_base::sync_with_stdio();
    cin.tie(0); cout.tie(0);
    int t=1;
    // cin>>t;
    while(t--) solve();
    return 0;
}
```

### 🔍 **Solution Approach:**
* Processes the string **without modifying it in-place** (i.e., no substring operations).
* Instead of removing/moving characters:
  * **Skips characters** using `i++` when needed.
  * **Appends characters** to the end in case of `Y`.
* All actions happen via index manipulations, which is **far more efficient**.

### Operations:
* **`V`**: Adds 5 to score.
* **`W`**: Adds 2 to score.
* **`X`**: Skips the next character by `i++`.
* **`Y`**: Appends the next character to the end, and skips it.
* **`Z`**: If followed by `V` or `W`, divides the score and skips the next character.

### ⏱ **Time Complexity:**
* **`O(N)`**
  * Each character is visited once or skipped, and even appending to the string (`str += str[i+1]`) is amortized `O(1)`.
### 🧠 **Space Complexity:**
* **`O(N)`**
  * Due to possible character appends from `Y`, final string length could double in worst case.
  * But still linear overall.
## ✅ Summary Table:

| Aspect               | Code-1                      | Code-2                          |
| -------------------- | --------------------------- | ------------------------------- |
| Approach             | Dynamic string mutation     | Index-based traversal           |
| Score Calculation    | Based on updated string     | Based on input string + appends |
| Efficiency           | Slow due to `substr()`      | Fast, avoids string mutation    |
| Time Complexity      | **O(N²)** (due to slicing)  | **O(N)**                        |
| Space Complexity     | **O(N)**                    | **O(N)**                        |
| Suitable for large N | ❌ Not efficient for large N | ✅ Suitable for large N          |

### ✅ Recommendation:
* **Code-2 is optimal** and should be preferred for large inputs (up to `10^6` as given in constraints).
