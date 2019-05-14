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

### Bottom-up Approach

In the bottom up approach, we divide the list into sublists of a single element at the beginning. Each of the sublists is then sorted already. Then from this point on, we merge the sublists two at a time until a single list remains.
The bottom up approach can be implemented iteratively. 

![](https://i.imgur.com/GpNZTKJ.png)

### Top-down Approach

Concrete example to see how the top-down merge sort algorithm works. 
As shown in the figure below, we are given an unordered list with 8 elements. 
The task is to sort the list in ascending order. 

![](https://i.imgur.com/E3HtEVB.png)


