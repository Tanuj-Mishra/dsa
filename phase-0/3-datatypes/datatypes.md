
## boolean
### <mark style="background: #FF5582A6;">practical use of boolean?</mark>
* We’ll usually use boolean to mark whether a certain process is done.
* Arrays of boolean to mark which components of an algorithm have finished.


## integers
### <mark style="background: #BBFABBA6;">range of each?</mark>
- integer is: `± 2* 10^9`
- long is: `± 9 * 10^18`
### <mark style="background: #FF5582A6;">`long` vs `long long`?</mark>
* storage given to `long` is architecture dependent.
	* windows: 4 bytes.
	* linux/mac: 8 bytes.
- where as,  `long long` is always at least 8 bytes by C++ standard, on all platforms.

### <mark style="background: #FF5582A6;">when to use bigger datatypes?</mark>
- If the input, output, or any intermediate values used in calculations exceed the range of a 32-bit integer, then a 64-bit integer must be used.
```cpp
    int a,b;             // There are 2 inputs that are <= 10^9
    cin >> a >> b;       // Take those 2 numbers as input
    cout<<a+b<<"\n";     // Print Their sum, '\n' to go to the next line.
    cout << 1LL*a*b;
    /* a*b would be an int and with the range it might overflow, so multiplying with 1LL (which is long long), will typecast it to long long. The order of evaluation will be (1LL*a)*b. */
```
### <mark style="background: #BBFABBA6;">suggestion with regard to contest on online judges?</mark>
- Contest problems are usually set such that the 64-bit integer is sufficient.

## real numbers
### problem with them?
- It is important to know that floating-point numbers are not exact because the binary architecture of computers can only store decimals to a certain precision.
- Hence, we should always expect that floating-point numbers are slightly off.
- Contest problems will accommodate this by either asking for the greatest integer less than 10k times the value or will mark as correct any output that is within a certain error range of the judge’s answer.
### which is more powerful?
- Doubles can represent more decimal numbers than floats. Long double is even more powerful.
### which to select?
- but note that this more power comes at a cost of memory. So try to use that should do the work. If memory is not going to be a crunch, use a long double for the most precise answer.

## char
### <mark style="background: #BBFABBA6;">what are they?</mark>
* Character variables represent a single Unicode character. They are returned when you access the character at a certain index within a string
### <mark style="background: #FF5582A6;">how arithmetic operation are allowed on characters?</mark>
- Characters are represented using the ASCII standard, which assigns each character to a corresponding integer; this allows us to do arithmetic with them.
```cpp
cout << ('f' - 'a')<<endl;
cout<<('a' + 1)<<endl;
cout<<char(('a' + 1))<<endl;
```
	5
	98
	b

### <mark style="background: #FF5582A6;">asci value of `a`, 'A' and '0'?</mark>
| Character | ASCII Value |
| --------- | ----------- |
| `'a'`     | **97**      |
| `'A'`     | **65**      |
| `'0'`     | **48**      |

### <mark style="background: #FF5582A6;">how to store characters, which require multiple bytes? how it is different from `char`?</mark>
* use `wchar_t`.
* haven't use it as of now.
#### 🧠 `wchar_t` vs `char`:

|Feature|`char`|`wchar_t`|
|---|---|---|
|Size|1 byte|2 or 4 bytes|
|Encoding|ASCII/UTF-8|UTF-16 or UTF-32|
|Prefix|none|`L`|
|I/O|`std::cout`|`std::wcout`|

## other learning
- use of `min` and `max`
- use of `log2`.
## setting precision
- defined in liberary `iomanip`.

| **Setting**                         | **Meaning**                                                  | **Example Output (`123.456789`)** | **Notes**                                                     |
| ----------------------------------- | ------------------------------------------------------------ | --------------------------------- | ------------------------------------------------------------- |
| `std::setprecision(n)` *alone*      | Sets **total significant digits** (before & after decimal).  | `123.46` or `1.2346e+02`          | May use **scientific notation** for large/small values.       |
| `std::fixed + std::setprecision(n)` | Sets **exact digits after the decimal point** (fixed-point). | `123.457`                         | Always uses **fixed-point notation**. No scientific notation. |

---

### Quick Examples:

```cpp
#include <iostream>
#include <iomanip>

int main() {
    double number = 123.456789;

    // Set precision to 5 digits in total
    std::cout << std::setprecision(5) << number << std::endl;  // Output might be in scientific notation for large numbers

    // Set precision to 2 digits after the decimal point, with fixed-point notation
    std::cout << std::fixed << std::setprecision(3) << number << std::endl;  // Output: 123.46


    return 0;
}

```
	123.46
	123.457

## pending
- They are returned when you access the character at a certain index within a string
	- in context of characters.
- Floating point numbers do not store as they look. Two same numbers can be stored differently.
- third point of [[#problem with them?]]
