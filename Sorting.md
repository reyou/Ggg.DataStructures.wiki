### selection sort (keep selecting smallest) O(n^2)
1. First, **find the smallest item** in the array and exchange it with the first entry (itself if the first entry 1. is already the smallest).
2.  Then, **find the next smallest item** and exchange it with the second entry.
3. Continue in this way until the entire array is sorted.

![](https://i.imgur.com/UXE4rxU.png)
![](https://i.imgur.com/J31rxLI.png)

### insertion sort O(n^2)
Unlike that of selection sort, the running time of insertion sort **depends on the initial order of the items** in the input. For example, if the array is large and its entries are already in order (or nearly in order), then insertion sort is much, much faster than if the entries are randomly ordered or in reverse order.

Insertion sort is **slow for large unordered arrays** because the only exchanges it does involve **adjacent entries**, so items can move through the array **only one place at a time**.

![](https://i.imgur.com/lkKc4mq.png)
![](https://i.imgur.com/eswrmb0.png)

### shellsort
Shellsort is a simple extension of insertion sort that gains speed by allowing exchanges of array entries that are far apart, to produce partially sorted arrays that can be efficiently sorted, eventually by insertion sort.

![](https://i.imgur.com/kLbb287.png)
![](https://i.imgur.com/qoJKD3M.png)


### mergesort
### quicksort
### heapsort

### Comparable

![](https://i.imgur.com/fIOYw9g.png)

### Bubble Sort
Bubble sort has a worst-case and average complexity of О(n2), where n is the number of items being sorted.

```
var bubbleSortFun = function (arr) {
    for (var i = 0; i < arr.length; i++) {
        for (var j = 1; j < arr.length; j++) {
            var left = arr[j - 1];
            var right = arr[j];
            if (left > right) {
                swap(arr, j - 1, j);
            }
        }
    }
}
var swap = function (arr, left, right) {
    var temp = arr[left];
    arr[left] = arr[right];
    arr[right] = temp;
}
var arr1 = [64, 34, 25, 12, 22, 11, 90]
bubbleSortFun(arr1);
console.log(arr1);
```