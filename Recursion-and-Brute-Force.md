### Letter Combinations of a Phone Number

![](https://i.imgur.com/uAAbc7Q.png)

![](https://i.imgur.com/6t3KY9Q.png)

![](https://i.imgur.com/y0vTSb3.png)

### Largest Rectangle in Histogram

![](https://i.imgur.com/UIjhAsk.png)

* Title:	algorithm - Maximize the rectangular area under Histogram - Stack Overflow
  * Url:	https://stackoverflow.com/questions/4311694/maximize-the-rectangular-area-under-histogram

![](https://i.imgur.com/v0m8dEq.png)

![](https://i.imgur.com/ruF5PMH.png)


### Same Tree - Iterative vs Recursion

#### Recursion

```
 public boolean isSameTree(TreeNode p, TreeNode q) {
    // p and q are both null
    if (p == null && q == null) return true;
    // one of p and q is null
    if (q == null || p == null) return false;
    if (p.val != q.val) return false;
    return isSameTree(p.right, q.right) && isSameTree(p.left, q.left);
  }
```

#### Iterative

```
var isSameTree = function(p, q) {
    let stack = [p, q];

    while (stack.length > 0) {
        var q = stack.pop();
        var p = stack.pop();
        // We don't return here like in the recursive solution, 
        // as we just want the execution to continue with the 
        // remaining elements in the stack.
        if (!p && !q) continue; 

        if (!p || !q) return false;

        if (p.val === q.val) {
            stack.push(p.left);
            stack.push(q.left);
            stack.push(p.right);
            stack.push(q.right);
        } else {
            return false;
        }
    }

    return true;
};
```



### Unfold Recursion - Risk of Stackoverflow

Unfortunately, not every recursion can be converted to tail recursion, and not every compiler supports the optimization of the tail recursion.

### Search a 2D Matrix II

![](https://i.imgur.com/orQGIFa.png)

#### Recursive

```
var searchMatrix = function(matrix, target) {
    if(!matrix || matrix.length == 0) return false;
    let result = resolve(matrix, 0, matrix[0].length - 1, target);
    return result;
};

function resolve(matrix, row, col, target) {    
    if(row >= matrix.length || col < 0) {
        return false;
    }    
    let val = matrix[row][col];
    if(val == target) {
        return true;
    }  
    if(target > val) {
        return resolve(matrix, ++row, col, target);
    }
    return resolve(matrix, row, --col, target);
}
```

#### Iterative

![](https://i.imgur.com/lJAgtun.png)


### Closest Binary Search Tree Value
If you feel there is a recursion in the problem, first figure out base case of the function.

```
var closestValue = function(root, target) {
    var child = target < root.val ? root.left : root.right;
    
    if (!child) return root.val;
    
    var closest = closestValue(child, target);
    
    return Math.abs(closest - target) < Math.abs(root.val - target) ? closest : root.val;
};
```

### Target Sum
```
/**
 * @param {number[]} nums
 * @param {number} S
 * @return {number}
 */
var findTargetSumWays = function(nums, S) {
  let result = resolve(nums, S, 0, 0);
  return result;
};

function resolve(nums, target, count, total) {
  if (count === nums.length) {
    if (total === target) {
      // console.log("found!");
      return 1;
    }
    return 0;
  }
  for (let i = count; i < nums.length; i++) {
    let val = nums[i];
    let val2 = val * -1;
    let res1 = resolve(nums, target, count + 1, total + val);
    let res2 = resolve(nums, target, count + 1, total + val2);
    return res1 + res2;
  }
  return 0;
}

// console.log(findTargetSumWays([1, 1], 0));
console.log(findTargetSumWays([1, 1, 1, 1, 1], 3));
```


### Power of N
```
function power(x, n) {
  if (n == 0) {
    return 1;
  }
  return x * power(x, n - 1);
}

console.log(power(2, 8));
```

### If there is any way to eliminate children (reduce the set of choices), do so!

![](https://i.imgur.com/gzsS2Wh.png)

### Non-recursive backtracking, using a stack

Backtracking is a rather typical recursive algorithm, and **any recursive algorithm can be rewritten as a stack algorithm**. In fact, that is how your recursive algorithms are translated into machine or assembly language.

If we do have an actual **tree data structure**, **backtracking** on it is **called depth-first tree searching**.

### Backtracking

Suppose the problem statement is to find three numbers whose sum of is 10 among these given numbers (3,2,7,5,6,8). we started with **3+2+7=12 which is greater than 10**. So we **backtrack** (means we move one step back), now added **3+2+5 = 10**. there we go and in this way found the required solution.

So backtracking means tracking (or moving) back in order to find other path to get the required solution.

### PrintBinary

````
function PrintBinary(n) {
  let builder = "";
  Resolver(builder, n);
}

function Resolver(builder, n) {
  if (builder.length == n) {
    console.log(builder);
    return;
  } else {
    for (let i = 0; i < 2; i++) {
      Resolver(builder + i.toString(), n);
    }
  }
}

PrintBinary(3);
````
````
000
001
010
011
100
101
110
111
````

### SolveSudoku
````
bool SolveSudoku(Grid<int> &grid)
{
int row, col;

if (!FindUnassignedLocation(grid, row, col)) return true; // success!

for (int num = 1; num <= 9; num++) { // consider digits 1 to 9
  if (NoConflicts(grid, row, col, num)) { // if looks promising,
    grid(row, col) = num; // make tentative assignment
    if (SolveSudoku(grid)) return true; // recur, if success, yay!
    grid(row, col) = UNASSIGNED; // failure, unmake & try again
    }
  }
  return false; // this triggers backtracking
}
````
### Recursive backtracking
Backtracking is an important tool for solving constraint satisfaction problems, such as crosswords, verbal arithmetic, Sudoku, and many other **puzzles**. **It is often the most convenient** (if not the most efficient) technique for parsing, for the **knapsack problem** and other combinatorial optimization problems.
```
bool Solve(configuration conf)
{
 if (no more choices) // BASE CASE
 return (conf is goal state);
 for (all available choices) {
 try one choice c;
 // recursively solve after making choice
 ok = Solve(conf with choice c made);
 if (ok)
 return true;
 else
 unmake choice c;
 }
 return false; // tried all choices, no soln found
}
```

***

### Classic exhaustive (including every possible element) subset pattern
````
void RecSubsets(string soFar, string rest)
{
 if (rest.empty())
cout << soFar << endl;
 else {
 RecSubsets(soFar + rest[0], rest.substr(1)); // include first char
 RecSubsets(soFar, rest.substr(1)); // exclude first char
 }
}
````
### Find all subsets of a set using recursion

```
/*
abc
    {}
    a
        ab
            abc
        ac
    b
        bc
    c
*/

function subsetprint(text) {
    let builder = "";
    subset(builder, text)
}
function subset(builder, rem) {
    console.log("subset: " + builder);
    if (rem.length == 0) {
        return;
    }
    for (let i = 0; i < rem.length; i++) {
        subset(builder + rem[i], rem.substring(i + 1));
    }
}
subsetprint("abc")
```
```
subset: 
subset: a
subset: ab
subset: abc
subset: ac
subset: b
subset: bc
subset: c
```

***

### Print All Permutations
```
/* 
abc
    a
        ab
            abc
        ac
            acb
    b
        ba
            bac
        bc
            bca
    c
        ca
            cab
        cb
            cba
*/
function permute(str) {
  return permute2("", str, []);
}
function permute2(builder, rem, results) {
  if (rem.length == 0) {
    results.push(builder);
    return results;
  }
  for (let i = 0; i < rem.length; i++) {
    // abc -> bc -> c
    let rem2 = rem.substring(0, i) + rem.substring(i + 1);
    // "" + [[a]bc]
    let builder2 = builder + rem.substring(i, i + 1);
    // ("a","bc")
    permute2(builder2, rem2, results);
  }
  return results;
}

let results = permute("abc");
console.log(results);
```
```
abc
acb
bac
bca
cab
cba
```
***

### Permutations - Backtracking

![](https://i.imgur.com/aVOWOuT.png)

### Reverse String
```
function reverse(text) {
  let result = explore(text, 0);
  console.log(result);
}
function explore(text, i) {
  if (i < text.length - 1) {
    let char = explore(text, i + 1);
    return char + text[i];
  }
  return text[i];
}

reverse("monday");
```
```
yadnom
```

***

* Title:	What should I do if I can't get my head around recursion and hence can't learn important algorithms? - Quora
  * Url:	https://www.quora.com/What-should-I-do-if-I-cant-get-my-head-around-recursion-and-hence-cant-learn-important-algorithms

> **Recursion is like opening a popup window**, and then **in the popup window another popup window** and so on… **until some condition is met with(in) the final popup window**.

> When the condition is met, you take **the value from the final popup window, close it, then (you could but do not have to) take the value from the next (deepest) popup**, and so on, **until all popups are closed**. This is why it is **easy to reverse the String using the recursion**, because you start collecting only when you reach the end of a String.


***

* Title:	Wrapping my head around recursion? : learnprogramming
  * Url:	https://www.reddit.com/r/learnprogramming/comments/3dmyap/wrapping_my_head_around_recursion/

> Imagine you are in a **line of blind folded people**. The person behind you asks you how many people are in front of you. Because you are **blindfolded you have no idea**. So you ask the person **in front of you**. This goes on and on and on. When it gets to the first person they reach out to tap the person in front of them on the shoulder and there is no one there! They realize they **must be the first person in line**. Soon enough **the person in front of you tells you he is 35th in line**, so you know **you are 36th, and the guy who asked you is 37th**.

> This could look like this in code:

````
whereInLine(person)
{
    int position;
    if(person.personInFront == NULL)
    {
        position = 1;
    }
    else
    {
        position = whereInLine(person.personInFront) + 1;
    }
    
    return position;
}
````

***

### Strengths
1. Wide applicability
2. Simplicity
3. Yields reasonable algorithms for some important problems (e.g., **matrix**
**multiplication**, **sorting**, **searching**, **string matching**)
### Weaknesses
1. Rarely yields efficient algorithms
2. Some brute-force algorithms are unacceptably slow
3. Not as constructive as some other design techniques

![](https://i.imgur.com/Z6z4QjHg.jpg)