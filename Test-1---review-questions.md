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


## Q4
Write the following function recursively:


s is a null terminated character string. This function returns true if s is a palindrome. A palindrome is a string that reads the same forwards and backwards. Thus: noon, mom, dad are all palindromes. table, texture, glass are not palindromes.

the above function can be a wrapper to a function that actually does the work

Try to write the function to O(n) run time where n is the length of s.

```cpp
bool isPalindrome(const char* s) {
    std::string tmp = s;          // 1
    return isPalindrome(tmp)      // 1 + the number of operations in function isPalindrome(s, 0, n)
}

bool isPalindrome(string s) {
    int n = s.length();             // 1
    if(n == 0 || n == 1) {          // 1 only if n=0; 3 only if n!=0
        return true;                // 1 only if n=0 or 1
    }
    int start = 0;                  // 1
    int end = n - 1;                // 2
    if(s[start] == s[end]) {        // 1 only if s.length > 1
        start++;                    // 1
        end--;                      // 1
        return isParlindrome(s.substr(start, end-start+1));   // 1 + number of operations in isParlindrome() <---- T(n-2)
                                                              // in above isParlindrome(), the length of sub string is n - 2
    }
   return false;                   // 1 only if s[start] != s[end]
}
```

**Step 1:** Let _n_ represent the length of string we are trying to figure out if it is parlindrome or not. And let _T(n)_ represent the number of operations needed in above fucntion.

**Step 2:** Count the number of operations as commented in each line. When length of string is greater than 1, the length of string will be decreased by 2 in each recalling isParlindrome(string s).

**Step 3:** Add up the number of operations together and find the expression of _T(n)_ as the following:
```
n         T(n)
0         (1 + 1) + (1 + 1 + 1) = 2 + 3 = T(0)
1         (1 + 1) + (1 + 3 + 1) = 2 + 5 = T(1)
2         (1 + 1) + (1 + 3) + (1 + 2 + 1 + 1 + 1) + (1 + 1 + 1) = (1 + 1) + (1 + 3) + (1 + 2 + 1 + 1 + 1) + T(0) - 2   
3         (1 + 1) + (1 + 3) + (1 + 2 + 1 + 1 + 1) + (1 + 3 + 1) = (1 + 1) + (1 + 3) + (1 + 2 + 1 + 1 + 1) + T(1) - 2
......
n         (1 + 1) + (1 + 3) + (1 + 2 + 1 + 1 + 1) + T(n-2) - 2      
```

**Step 4:** simplify the expression and find the polynomial equation of _T(n)_

_T(n)_ = (1 + 1) + (1 + 3) + (1 + 2 + 1 + 1 + 1) + T(n-2) - 2 = T(n-2) + 10

When n is odd, _T(n)_ = (n-1)/2 * 10 + T(1) = 5n - 5 + 7 = 5n + 2

When n is even, _T(n)_ = n/2 * 10 + T(0) = 5n + 5

**Step 5:** Since the dominating term in above _T(n)_ equation is 5n, The big-O notation of _T(n)_ is _O(n)_



## Q5
Given the following:
```cpp
class Stack{
   ...
public:
   void push(int v);      
   void pop();           
   int top();            
   bool isEmpty();        
};
```
and
```cpp
class Queue{
   ...
 public:
   void enqueue(int v);
   void dequeue();
   int front();
   bool isEmpty();   

};
```
Write the function
```cpp
void ReOrder(int newarr[], int arr[],int size);
```

This function creates newarr from the values in arr using the following rules:
```
size is length of arr
The value 0 separates arr into "chunks"
Each "chunk" can hold both positive and negative values in any order
```
When creating newarr, each chunk must satisfy the following rules:
```
All negative values go before all positive values
All negative values are added in the same order as their original order.
All positive values are added opposite to their original order
The 0 that was used to separate each chunk is not added to newarr.
```
Example:
```
Suppose arr={-3,2,-1,5,1,-4,0,11,12,13,-11,-12};
then when you create newarr, newarr should have the following:
{-3,-1,-4,1,5,2,-11,-12,13,12,11}
```
```cpp
void ReOrder(int newarr[], int arr[],int size) {
    Stack s;
    Queue q;
    int j = 0;
    for(int i = 0; i < size; i++){
        if(arr[i] < 0) {
            q.enqueue(arr[i]);
        }
        else if(arr[i] > 0) {
            s.push(arr[i]);
        }
        else {
            for(; !q.isEmpty(); j++){
                newarr[j] = q.front();
                q.dequeue();
            }
            for(; !s.isEmpty(); j++){
                newarr[j] = s.top();
                s.pop();
            }
        }
    }
}
```

## Q6
When using a singly linked list to implement a stack, is it better for insertions to occur at the front or back of the list (or does it matter)? Why?

**Answer:** Insertion at the front or back of the list depends on the implementation of the singly list. If the singly list is implemented with only one pointer to its first node, run time of insertion at the front of the list will be O(1), but insertion at the back of the list will be O(n), which means insertion at the front is more efficient than back. If the singly list is implemented with a pointer to its first node and one more end pointer to the list, run time of insertion at the front or back of the list will the same, O(1).

## Q8
Describe what you will need to implement a queue using an array such that you have O(1) runtimes for enqueue() and dequeue() operations. Do this WITHOUT using code (ie what do you need, why do you need it, but don't just code dump)

**Answer:** An array needs to store the data for Queue and two indexes to track the front and back of the queue, respectively. 

The first index (front_) is used to track the front and dequeue() at the front by increasing the front_. The second index back_ is used to track the back of the queue and enqueue() at the back by increasing the back_.

In order to avoid lots of unused spaces at the front and out of space, the array should be treated as if a ring, which means the next element of the last element is the first element of array and the previous element of the first element is the last element of the array.