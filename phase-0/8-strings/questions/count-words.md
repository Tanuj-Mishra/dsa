link: https://maang.in/problems/Count-Letters-1191

## use below in case above link doesn't work
### 📝 **Problem Description**
Given a string `S`, determine how many times each letter occurs in the string.
### 📥 **Input Format**
* A single line containing the string `S`.
### 📤 **Output Format**
For each character that appears in `S`, print a single line in the following format:
```
X : Y
```
Where:
* `X` is the character (a lowercase letter).
* `Y` is the number of times that character appears in `S`.
### 📌 **Constraints**
* `1 ≤ |S| ≤ 10^7`
  (where `|S|` is the length of the string)
* The string consists of **only lowercase English letters** (`'a'` to `'z'`).
### 📚 **Example**
**Input:**
```
regff
```
**Output:**
```
e : 1
f : 2
g : 1
r : 1
```

## solution
## test cases
- `a`: string of length 1.
- `ab`: both starting and ending of length 1.
- `aab`: ending char has length 1.
- `aabb`: ending char has length more then 1.

## method-1
- using fixed size array, i.e. size of array is independent of size, therefore, it's O(1).


### Approach: Using an Array of Size 26
Since the string consists of only **lowercase English letters**, we can use a fixed-size array of size `26` to count the frequency of each character.
#### **Steps:**
1. **Initialize** an array `arr` of size `26` with all elements set to `0`.
2. **Iterate** over each character in the string `S`:
   * For each character `c`, increment `arr[c - 'a']` by `1`.
3. After counting the frequencies, **iterate** over the array `arr` from index `0` to `25`:
   * If `arr[i] > 0`, output the character corresponding to `i + 'a'` and its frequency `arr[i]`.
#### **Why this works:**
This method avoids the need for a hashmap or dictionary, since the possible characters (`a` to `z`) are limited and known in advance.
#### **Time Complexity:**
* `O(|S|)` — where `|S|` is the length of the string.
#### **Space Complexity:**
* `O(1)` — constant space, since the array size is fixed at 26 regardless of input size.

### code
```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define endl '\n'

void solve()
{
    string str;
    cin>>str;
    int n = str.length();

    int arr[26] = {0};

    for(int i = 0; i < n; i++) {
        int index = str[i]-'a';
        arr[index]++;
    }

    for(int i = 0; i < 26; i++) {
        if(arr[i] != 0)
            cout << char(i + 'a') << " : " << arr[i] << endl;
    }

}

signed main()
{

    ios_base::sync_with_stdio();
    cin.tie(0); cout.tie(0);
    int t=1;
    // cin>>t;
    while(t--) solve();
    return 0;
}
```

## method-2
- without making extra array or something, but with time complexity of O(nlogn).

### approach: Using Sorting
Since the string consists of only lowercase English letters, and we want to count the frequency of each character, one alternative to using an array is **sorting the string first**. After sorting, all identical characters appear next to each other, which allows us to count consecutive groups efficiently.
#### Steps
1. Sort the string `str` in ascending order. This groups all identical characters together.
2. Initialize two pointers:
   * `left` — points to the start of a group of identical characters
   * `right` — used to find the end of that group
3. Iterate over the string using `right`:
   * If the current character is the same as the previous one (`str[right] == str[right - 1]`), continue incrementing `right`.
   * If it changes, it means the previous group has ended:
     * Print `str[left]` (the character) and the count `right - left`.
     * Set `left = right` to begin the next group.
4. After the loop, print the frequency for the last group (since it doesn’t get printed inside the loop).
#### Time Complexity
* Sorting takes **O(n log n)**
* The loop to count frequencies runs in **O(n)**
* **Total Time Complexity:** `O(n log n)`
#### Space Complexity
* **O(1)** auxiliary space (ignoring input size), since sorting is done in-place and only a few integer variables are used.


### code
```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define endl '\n'

void solve()
{
    string str;
    cin>>str;

    int n = str.length();

    sort(str.begin(), str.end());

    int left = 0;
    int right = 1;

    while(right<n) {
        if(str[right] == str[right-1]) {
            right++;
        }
        else {
            cout<<str[left]<<" : "<< right-left<< endl;
            left=right;
            right++;
        }
    }
    cout<<str[left]<<" : "<< right-left << endl;

}

signed main()
{

    ios_base::sync_with_stdio();
    cin.tie(0); cout.tie(0);
    int t=1;
    // cin>>t;
    while(t--) solve();
    return 0;
}
```

### code
