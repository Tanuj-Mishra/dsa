
last revision done on: `30 july 2025`.

## <mark style="background: #FF5582A6;">what</mark> is approach for it
- think of it as 2D.
### <mark style="background: #BBFABBA6;">what</mark> is y and x axis here?
- i is y axis, and j is x axis.
### <mark style="background: #BBFABBA6;">what</mark> are coordinates?
- coordinates are: (0,0), (0,c-1), (r-1,0), (r-1,c-1)
___
## <mark style="background: #BBFABBA6;">what</mark> is inclination of equation?
- in terms of `y = mx + c`, here `m` is always 1.
## <mark style="background: #BBFABBA6;">what</mark> are types of diagonal
![[src/excalidraw/patterns]]

#### 1. primary
- passing through, (0,0)
    - for square, it will also pass through, (r-1,c-1), but for rectangle it will not.
#### 2. secondary
- it has two options, for rectangle:
    1. passing through, (0,c-1): one passing through x-axis.
    2. passing through, (r-1,0): one passing though y-axis.
- for square it will be only one, as there r==c.

## what is template of pattern questions?
```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n';

char print(int i, int j, int r, int c)
{
    // line
    if(i == j) return '*';

    // default case
    return '.';
}

void solve()
{
    int r, c;
    cin>>r>>c;

    for(int i = 0; i < r; i++) {
        for(int j = 0; j < c; j++) {
            cout<<print(i,j,r,c)<<" ";
        }
        cout<<endl;
    }

}

int main()
{
    ios_base::sync_with_stdio();
    cin.tie(0);cout.tie(0);
    int t;
    cin>>t;
    while(t--) {
        solve();
    }
}

```

## common mistake?
- although, we are thinking in terms of 2-d lines, but it is different from regular 2-D in following two ways
    - here fourth quadrant is there.
    - x is j, and y is i.

## short comings?
- difficult, in questions, like [these](https://maang.in/problems/Another-Pyramid-Pattern).
- need some more practice in pattern like these.

## drawing basic lines
- take below as sample template, and add `print()` function for each question.
- will draw lines for square and rectangle pattern, so will be calling the `print()` function for them.
```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n';

char print(int i, int j, int r, int c)
{
    // line
    // code here

    // default case
    return '.';
}

void solve()
{
    int r, c;

    cout<<"sqaure of 5*5\n"<<endl;
    r = 5;
    c = 5;
    for(int i = 0; i < r; i++) {
        for(int j = 0; j < c; j++) {
            cout<<print(i,j,r,c)<<" ";
        }
        cout<<endl;
    }

    cout << "\n\nrectangle of 5*10\n" << endl;
    r = 5;
    c = 10;
    for(int i = 0; i < r; i++) {
        for(int j = 0; j < c; j++) {
            cout<<print(i,j,r,c)<<" ";
        }
        cout<<endl;
    }


}

int main()
{
    ios_base::sync_with_stdio();
    cin.tie(0);cout.tie(0);
    solve();
}
```


### draw lines(start, end, anything in between), parallel to y-axis
`if(j == 0) return '*';`
`if(j == c-1) return '*';`
`if(j == c/2) return '*';`
### draw lines(start, end, anything in between), parallel to x-axis
`if(i == 0) return '*';`
`if(i == r-1) return '*';`
`if(i == r/2) return '*';`

### draw lines, passing through diagonals, primary and secondary
- primary: `if(i == j) return '*';`.
___
- secondary(for rectangle, below distinct is there, for square, both are same)
    - passing through x-axis, i.e., (0,c-1)
        - `if(i+j==c-1) return '*';`
    - passing through x-axis, i.e., (r-1,0)
        - `if(i+j==r-1) return '*';`
## general equation of lines
### parallel to y-axis
- `j==k`;
### parallel to x-axis
- `i==k`;
### primary diagonal
- `i==j`;
### secondary diagonal
- `i+j==k`;

## how to change them as per need?
- put cordinate point in it,
    - priority of point; origin is possible, then point of axis, if it's not there, any any normal point can be used.
- for eg: line primary diagonal is: `i == j`,
    - now if we want it to shift upwards, then it must statisfy the point, `(0,1)`,
        - for which the equation must be changed to `i+1 == j`.
    - to make the use of area, above it, the same point must statisy the equation,
        - so the equation becomes `i >= j`.

## shifting diagonal lines
> we have already shifted basic lines, while drawing them.
### primary diagonal, upwards
`if(i+2==j) return '*';` // shift up by two
### primary diagonal, downwards
`if(i==j+2) return '*';` // shift down by two
### secondary diagonal, upwards
`if( i+j+2 == c-1 ) return '*';`    // move upward
### secondary diagonal, downwards
`if( i+j-2 == c-1 ) return '*';`    // move downward

## area under lines
- these are, standard lines, x-axis and y-axis are passing through center.
### area left to line parallel to y-axis
- `if(j<c/2) return '*';`
### area right to line parallel to y-axis
- `if(j>c/2) return '*';`
### area above line, parallel to x-axis
- `if(i<r/2) return '*';`
### area below line, parallel to x-axis
- `if(i>r/2) return '*';`
### area above, to primary diagonal
- `if(i<j) return '*';`
### area below, to primary diagonal
- `if(i>j) return '*';`
### area above, to secondary diagonal
- `if(i+j<r-1) return '*';`
- `if(i+j<c-1) return '*';`
### area below, to secondary diagonal
- `if(i+j>r-1) return '*';`
- `if(i+j>c-1) return '*';`

## practice problems
### 1. pyramid of size (5*9)
```
. . . . * . . . .
. . . * * * . . .
. . * * * * * . .
. * * * * * * * .
* * * * * * * * *
```

#### solution


```handdrawn-ink
{
	"versionAtEmbed": "0.3.4",
	"filepath": "Ink/Drawing/2025.7.27 - 11.26am.drawing",
	"width": 500,
	"aspectRatio": 1
}
```

```cpp
if(i+c/2>=j && i+j>=c/2) return '*';
```




- 
- [pattern-problem-1](https://maang.in/problems/Pattern-Problem-1-AZ101)
## other