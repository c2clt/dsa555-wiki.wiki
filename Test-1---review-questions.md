# Q1
**What is the run time of the following functions:**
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

In the loop, there will be _n_ times iterations, so the number of operations should multiply_ n_.

**Step 3:** Add up all the number of operations each line together. Therefore _T(n) _= 1 + 1 + (1 + 1) * n + 1 * n + 1.

**Step 4:** Simplify the expression of _T(n)_ and find the polynomial equation.

_T(n)_ = 3n + 3

**Step 5:** It is obvious that the dominating part in above _T(n)_ equation is 3n. Therefore the big-O notation _T(n)_ is_ O(n)_ with linear growth trend 

