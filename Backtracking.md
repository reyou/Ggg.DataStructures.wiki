### Word Search

![](https://i.imgur.com/HUoBhpR.png)
![](https://i.imgur.com/1SRQY72.png)

### Implement permutation of k items out  of n items

![](https://i.imgur.com/y6rbqNW.png)

### Divide and Conquer VS. Backtracking

1. Often the case, the **divide-and-conquer problem has a sole (single) solution**, while the **backtracking problem has unknown number of solutions**. For example, when we apply the merge sort algorithm to sort a list, we obtain a single sorted list, while there are many solutions to place the queens for the N-queen problem.

1. **Each step in the divide-and-conquer** problem is indispensable (**that cannot be set aside or ignored**) to build the final solution, while **many of steps in backtracking problem might not be useful** to build the solution, but serve as attempts to search for the potential solutions. For example, each step in the merge sort algorithm, i.e. divide, conquer and combine, are all **indispensable** to build the final solution, while there are many trials and errors during the process of building solutions for the N-queen problem.

1. When building the solution in the **divide-and-conquer algorithm**, we have a **_clear and predefined path_**, though there might be several different manners to build the path. 
While in the **backtracking problems**, one **does not know in advance the exact path to the solution**. For example, in the top-down merge sort algorithm, we first recursively divide the problems into two sub-problems and then combine the solutions of these sub-problems. The steps are **clearly defined** and the number of steps are fixed as well. While in the N-queen problem, if we know exactly where to place the queens, it would only take N steps to do so. When applying the backtracking algorithm to the N-queen problem, we try many candidates and many of them do not eventually lead to a solution but **abandoned** at the end. As a result, we do not know beforehand how many steps exactly it would take to build a valid solution. 

### Abandons a candidate

Backtracking is a general algorithm for finding all (or some) solutions to some computational problems (**notably constraint satisfaction problems**), which incrementally builds candidates to the solution and **abandons a candidate ("backtracks")** as soon as it determines that the **candidate cannot leads to a valid solution**.

### Generate Parentheses

![](https://i.imgur.com/8DOttHI.png)

for n = 2 we know that we have 

* 2 left parentheses ((  
* 2 right parentheses ))

so for each recursive call we are going to take 2 decisions:

1. Can we put a left parentheses?
1. Can we put a right parentheses?

**How do we know** if we are able to put a left or right parentheses at each recursive call?

We can put a **left parentheses** as long as we have at least one left parentheses available but 
for the **right ones** we can add them only when we have more right parentheses available because we know that we have already added the corresponding left parentheses before adding the right one.

![](https://i.imgur.com/VwT8teQ.png)

```
var generateParenthesis = function(n) {
    let buffer = "";
    let col = [];
    let open = 0;
    let close = 0;
    resolve(open, close, n, buffer, col);
    return col;
};

function resolve(open, close, n, buffer, col) {
    if (close == n) {
        col.push(buffer);
        return;
    } else {
        if (open < n) {
            resolve(open + 1, close, n, buffer + "(", col)
        }
        if (open > close) {
            resolve(open, close + 1, n, buffer + ")", col);
        }        
    }
}
```

### Combinations

![](https://i.imgur.com/ZZTpOWt.png)

![](https://i.imgur.com/I29upqH.png)

```
/**
 * @param {number} n
 * @param {number} k
 * @return {number[][]}
 */
var combine = function(n, k) {
  let collection = [];
  let buffer = [];
  resolve(n, k, buffer, collection);
  return collection;
};

function canPlace(buffer, val, k) {
  if (buffer.length == k) {
    return false;
  }
  for (let i = 0; i < buffer.length; i++) {
    if (buffer[i] >= val) {
      return false;
    }
  }
  return true;
}

function resolve(n, k, buffer, collection) {
  if (buffer.length == k) {
    return;
  }
  for (let i = 1; i <= n; i++) {
    let isPlace = canPlace(buffer, i, k);
    if (isPlace) {
      buffer.push(i);
      resolve(n, k, buffer, collection);
      if (buffer.length == k) {
        collection.push(buffer.slice(0));
      }
      buffer.pop();
    }
  }
  return;
}

console.log(JSON.stringify(combine(4, 2)));
```

### Sudoku Solver

```
  Find row, col of an unassigned cell
  If there is none, return true
  For digits from 1 to 9
    a) If there is no conflict for digit at row, col
        assign digit to row, col and recursively try fill in rest of grid
    b) If recursion successful, return true
    c) Else, remove digit and try another
  If all digits have been tried and nothing worked, return false

```

![](https://i.imgur.com/P89sIfV.png)

### Robot Room Cleaner

![](https://i.imgur.com/VWeFlaw.png)

```
var cleanRoom = function(robot) {
  resolve(robot, 0, 0, 0, {});
};

let directions = [[-1, 0], [0, 1], [1, 0], [0, -1]];
function resolve(robot, row, col, dir, visited) {
  visited[`${row}-${col}`] = 1;
  robot.clean();
  // going clockwise 0: up, 1: right, 2: bottom, 3: left
  for (let i = 0; i < 4; i++) {
    let newDir = (dir + i) % 4;
    let newRow = row + directions[newDir][0];
    let newCol = col + directions[newDir][1];
    if (!visited[`${newRow}-${newCol}`] && robot.move()) {
      resolve(robot, newRow, newCol, newDir, visited);
      rollback(robot);
    }
    // turn the robot following chosen direction: clockwise
    robot.turnRight();
  }
}

function rollback(robot) {
  // [][->] -> [->][]
  robot.turnRight();
  robot.turnRight();
  robot.move();
  robot.turnRight();
  robot.turnRight();
}
```

### N-Queens II

![](https://i.imgur.com/j8aNDzs.png)

```
function resolve(matrix, row, target, total) {
  if (row >= target) {
    return total + 1;
  }
  for (let col = 0; col < target; col++) {
    let isPlace = tryPlace(matrix, row, col);
    if (isPlace) {
      total = resolve(matrix, row + 1, target, total);
      matrix[row][col] = 0;
    }
  }
  return total;
}
```

![](https://i.imgur.com/2myeNQ3.png)

### Template

```
def backtrack(candidate):
    if find_solution(candidate):
        output(candidate)
        return
    
    # iterate all possible candidates.
    for next_candidate in list_of_candidates:
        if is_valid(next_candidate):
            # try this partial candidate solution
            place(next_candidate)
            # given the candidate, explore further.
            backtrack(next_candidate)
            # backtrack
            remove(next_candidate)
```

Conceptually, one can imagine the procedure of backtracking as the **tree traversal**. Starting from the root node, one sets out to search for solutions that are located at the leaf nodes. 

Each intermediate node represents a partial candidate solution that could potentially lead us to a **final valid solution**. At each node, we would **fan out** to move one step further to the final solution, i.e. we iterate the child nodes of the current node. 

Once we can determine if certain node **cannot possibly lead to a valid solution**, we **abandon** the current node and **backtrack** to its parent node to explore other possibilities. It is due to this backtracking behaviour, the backtracking algorithms are often much faster than the brute-force search algorithm, since **it eliminates many unnecessary exploration**. 

![](https://i.imgur.com/EYTZuXs.png)


### No backtracking Case

Fill an array with all evens.

```
// fill the array with all evens (2, 4, 6 ..)

function getRandom(min, max) {
  var random = Math.floor(Math.random() * (+max - +min)) + +min;
  return random;
}

function fillArray(n) {
  let arr = [];
  resolve(arr, n);
  return arr;
}

function resolve(arr, n) {
  // base case
  if (arr.length == n) {
    return true;
  }
  let number = getRandom(0, 10);
  if (number % 2 == 0) {
    arr.push(number);
  }
  // retry
  return resolve(arr, n);
}

// fill array with 10 random even numbers
let result = fillArray(10);
console.log(result);
```


