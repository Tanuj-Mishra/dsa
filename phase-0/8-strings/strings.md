
## different ways to initialize a string in c++?
```cpp
    string a;
    string b = "abc";
    string c(b);
    string d("def");
    string e = b;

    cout<<"a: " << a << endl;
    cout<<"b: " << b << endl;
    cout<<"c: " << c << endl;
    cout<<"d: " << d << endl;
    cout<<"e: " << e << endl;
```

## What is one major advantage of C++ `std::string` over C-style strings?
* C++ `std::string` class handles memory allocation automatically, allowing dynamic resizing.

## What happens when you input a string with spaces using `cin >> f_name;` where `f_name` is a `std::string`?
* `cin` stops reading input at the first space encountered.

- question: [[count-words]]
- 