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