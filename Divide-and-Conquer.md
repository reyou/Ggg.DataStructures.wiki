### Intro

A **divide-and-conquer algorithm works by recursively** breaking the problem down into two or more sub-problems of the same or related type, **until these sub-problems become simple enough to be solved directly**. Then one combines the results of sub-problems to form the final solution.

### Quick Sort

![](https://i.imgur.com/IMHOYYq.png)

### Pseudocode template

```
def divide_and_conquer( S ):
    # (1). Divide the problem into a set of subproblems.
    [S1, S2, ... Sn] = divide(S)

    # (2). Solve the subproblem recursively,
    #   obtain the results of subproblems as [R1, R2... Rn].
    rets = [divide_and_conquer(Si) for Si in [S1, S2, ... Sn]]
    [R1, R2,... Rn] = rets

    # (3). combine the results from the subproblems.
    #   and return the combined result.
    return combine([R1, R2,... Rn])
```

### Merge Sort

```
// Split the array into halves and merge them recursively 
function mergeSort (arr) {
  if (arr.length === 1) {
    // return once we hit an array with a single item
    return arr
  }

  const middle = Math.floor(arr.length / 2) // get the middle item of the array rounded down
  const left = arr.slice(0, middle) // items on the left side
  const right = arr.slice(middle) // items on the right side

  return merge(
    mergeSort(left),
    mergeSort(right)
  )
}

// compare the arrays item by item and return the concatenated result
function merge (left, right) {
  let result = []
  let indexLeft = 0
  let indexRight = 0

  while (indexLeft < left.length && indexRight < right.length) {
    if (left[indexLeft] < right[indexRight]) {
      result.push(left[indexLeft])
      indexLeft++
    } else {
      result.push(right[indexRight])
      indexRight++
    }
  }

  return result.concat(left.slice(indexLeft)).concat(right.slice(indexRight))
}
```


### Bottom-up Approach

In the bottom up approach, we divide the list into sublists of a single element at the beginning. Each of the sublists is then sorted already. Then from this point on, we merge the sublists two at a time until a single list remains.
The bottom up approach can be implemented iteratively. 

![](https://i.imgur.com/GpNZTKJ.png)

### Top-down Approach

Concrete example to see how the top-down merge sort algorithm works. 
As shown in the figure below, we are given an unordered list with 8 elements. 
The task is to sort the list in ascending order. 

![](https://i.imgur.com/E3HtEVB.png)


