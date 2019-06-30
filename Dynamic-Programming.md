### Target Sum

![](https://i.imgur.com/H3fgwUA.png)

#### 1) Naive brute force solution
![](https://i.imgur.com/qLUy9d5.png)

#### 2) Top down dynamic programming solution
![](https://i.imgur.com/YxNHk1y.png)

#### 3) Bottom-up dynamic solution

![](https://i.imgur.com/PGqEGBr.png)

***


### 0-1 Knapsack

![](https://i.imgur.com/x6zHmo9.png)
![](https://i.imgur.com/kVyKvpJ.png)

#### 1) Naive brute force solution
![](https://i.imgur.com/jsCnEbx.png)
![](https://i.imgur.com/m5OKPBI.png)

#### 2) Top-Down Cached (Memoization) approach
![](https://i.imgur.com/VwbMVgT.png)
![](https://i.imgur.com/YCd8j8K.png)

#### 3) Bottom-Up Dynamic (Iterative) solution

![](https://i.imgur.com/pUIWxX7.png)

#### 4) Optimized bottom up solution with 1-D cache

![](https://i.imgur.com/gpP4TO5.png)

***


### Square Sub-matrix
![](https://i.imgur.com/qVvdbCH.png)

#### Brute force solution
![](https://i.imgur.com/zR4XKef.png)

#### Top-down approach
![](https://i.imgur.com/2ck43F7.png)

#### Bottom-up approach
![](https://i.imgur.com/Utf0Hsc.png)

***

### Intro
if you need to find the **biggest/smallest/longest/shortest something**, you should write code that **goes through every possibility and then compares them** all to find the best one.

### Top-down and bottom-up
Top-down and bottom-up refer to two general approaches to dynamic programming. 

#### Top-Down Solution (Recursive)
**A top-down** solution starts with the **final result** and recursively breaks it down into subproblems.

![](https://i.imgur.com/0ISRSIU.png)

#### Bottom-Up Solution (Iterative)
The **bottom-up method** does the opposite. It takes an iterative approach to solve the subproblems first and then works up to the desired solution.

![](https://i.imgur.com/N4sVbDa.png)

### Overlapping Subproblems
Overlapping sub-problems means that when you split your problem into sub-problems, you sometimes get the same
subproblem multiple times. With the Fibonacci example, if we want to compute `fib(5)`, we need to compute `fib(4)` and
`fib(3)`. However, to compute `fib(4)`, we need to compute `fib(3)` again. 

This is a **wasted effort**, since we’ve already computed the value of `fib(3)`.
Dynamic programming relies on overlapping sub-problems, because it uses memory to save the values that have already
been computed to avoid computing them again. The more overlap there is, the more computational time is saved.

### Optimal Substructure

Optimal substructure requires that you can solve a problem based on the solutions of sub-problems. For example, if you
want to calculate the 5th Fibonacci number, it can be solved by computing `fib(5) = fib(4) + fib(3)`. It is not necessary to know any more information other than the solutions of those two sub-problems, in order to get the solution.

A useful way to think about optimal substructure is **whether a problem can be easily solved recursively**. 
Recursive solutions inherently solve a problem by breaking it down into smaller sub-problems. 

**If you can solve a problem recursively, it most likely has an optimal substructure**.

### Recursion
**Recursion is the key to understanding dynamic programming**. Dynamic programming involves **breaking problems down into smaller sub-problems**. If you struggle with recursion, work on it before attempting to do dynamic programming.

Generally speaking, dynamic programming is the technique of **storing repeated computations in memory**, rather than recomputing them every time you need them. The ultimate goal of this process is to **improve runtime**. Dynamic programming allows you to **use more space to take less time**.

The following two characteristics are required of all problems that can be optimized using dynamic programming: 

1. Optimal substructure 
1. Overlapping sub-problems.

***

### Coin Change

![](https://i.imgur.com/KgIH00E.png)
![](https://i.imgur.com/nQNV7L3.png)
![](https://i.imgur.com/6Qk48kt.png)
![](https://i.imgur.com/17pHuGd.png)

***

### Longest Palindromic Substring

![](https://i.imgur.com/yD4d3KH.png)
![](https://i.imgur.com/iOfk4Sm.png)

***

### Longest Common Subsequence Dynamic Programming 

![](https://i.imgur.com/NuqW0kH.png)

![](https://i.imgur.com/R6HnxVY.png)

***

### Integer partition / Coin Change Problem (Algorithm) Dynamic Programming (Discrete Math)

* Title:	Integer partition / Coin Change Problem (Algorithm) Dynamic Programming (Discrete Math) - YouTube
  * Url:	https://www.youtube.com/watch?v=ZaVM057DuzE

![](https://i.imgur.com/xJHjpGg.png)


***

### Equal Subset Sum Partition

![](https://i.imgur.com/QUb4Kvw.png)

#### Brute force solution

![](https://i.imgur.com/rk9O8tI.png)

#### Top-down DP with memoization

![](https://i.imgur.com/2gJNfpZ.png)

#### Bottom-up dynamic programming

![](https://i.imgur.com/mJzRf1q.png)
![](https://i.imgur.com/2qsuzjr.png)

