## Q1
What is the run time of the following functions:
***

**Step 1**: Let _n_ represent the data size in f1() function; let _T(n)_ represent the number of operations needed in f1() function using the following code;

```cpp
int f1(int n){
    int rc=1;              // 1
    for(int i=0;i<n;i++){  // 1 + (1 + 1) * n
        rc+=1;             // 1 * n
    }
    return rc;            // 1
}
```
**Step 2:** Count the number of operations in f1(), as commented in above code each line. 

In the loop, there will be _n_ times iterations, so the number of operations should multiply _n_.

**Step 3:** Add up all the number of operations each line together. Therefore _T(n)_ = 1 + 1 + (1 + 1) * n + 1 * n + 1.

**Step 4:** Simplify the expression of _T(n)_ and find the polynomial equation.

_T(n)_ = 3n + 3

**Step 5:** It is obvious that the dominating part in above _T(n)_ equation is 3n. Therefore the big-O notation _T(n)_ is _O(n)_ with linear growth trend 


## Q2
What is the run time of the following functions:
***
```cpp
int f1(int n){
    int rc=1;              // 1
    for(int i=0;i<n;i+=2){ // 1 + (n/2 + 1) * (1 + 1)
        rc+=1;             // (n/2 + 1) * 1
    }
    return rc;             // 1
}
```
**Step 1:** Let _n_ represent the data size in f1(); let _T(n)_ represent the number of operations needed in f1() using the following code;

**Step 2:** Count the number of operations as commented in each line. In the loop, the iterations will happen (_n_/2+1) times.

**Step 3:** Add up all the number of operations in each line together. Hence _T(n)_ = 1 + 1 + (n/2 + 1) * (1 + 1) + (n/2 + 1) * 1 + 1

**Step 4:** Simplify the expression of _T(n)_ and find the polynomial equation

_T(n)_ = 1.5n + 6

**Step 5:** Therefore the big-O notation of _T(n)_ is _O(n)_ since its dominating term is 1.5n when ignoring the constant part.


## Q3
Suppose that the function function1(n) has a run time of O(n) and function2(n) has a run time of O(n^2) What is the run time of f1(n)?
```cpp
int f1(int n){
    function1(n);  // T1(n): # of operations in function1(n)
    function2(n);  // T2(n): # of operations in function2(n)
}
```

Let _n_ represent the data size in f1(n) and let _T(n)_ represent the number of operations needed in f1(n). 

As commented in above code, _T(n)_ should be the total number of operations needed in function1(n) and function2(n) (_T(n) = T1(n) + T2(n)_).

Because the function function1(n) has a run time of _O(n)_ and function2(n) has a run time of _O(n^2)_, the dominating terms in function1() and function2() should be a * n and b * n^2 (a and b are constants). Therefore, T(n) should be estimated as _T(n) = a * n + b * n ^2_.

When _n_ becomes extremely big, the dominating term in _T(n)_ will be b * n ^2 part. Hence the big-O notation of _T(n)_ is _O(n^2)_.