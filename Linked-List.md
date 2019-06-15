### Longest Palindromic Substring

![](https://i.imgur.com/yD4d3KH.png)
![](https://i.imgur.com/iOfk4Sm.png)

### LRU Cache   

![](https://i.imgur.com/PlPzE0H.png)

![](https://i.imgur.com/J0CkTUd.png)

![](https://i.imgur.com/rgGtut1.png)


### Rotate List

![](https://i.imgur.com/5Hdx34J.png)

![](https://i.imgur.com/5HRGmPC.png)

### Copy List with Random Pointer

![](https://i.imgur.com/SJJlfDO.png)

![](https://i.imgur.com/wOCH3uk.png)

![](https://i.imgur.com/3x53SGM.png)

### Insert into a Cyclic Sorted List

![](https://i.imgur.com/FPpxOAh.png)

![](https://i.imgur.com/bPj8vs7.png)

### Flatten a Multilevel Doubly Linked List

![](https://i.imgur.com/2Q69VCE.png)

![](https://i.imgur.com/kZNt9lq.png)

### Add Two Numbers

![](https://i.imgur.com/m5WcU7N.png)

![](https://i.imgur.com/Tv60Omo.png)

### Merge Two Sorted Lists

![](https://i.imgur.com/eCvTWkz.png)

![](https://i.imgur.com/GgPJEy2.png)

### Merge two sorted Linked Lists to form a new Sorted Linked List

![](https://i.imgur.com/YzjhBh2.png)

![](https://i.imgur.com/50wcEUF.png)

### Palindrome Linked List

![](https://i.imgur.com/UvBsScF.png)

![](https://i.imgur.com/vCSProC.png)

### Odd Even Linked List

![](https://i.imgur.com/SUb1QlH.png)

![](https://i.imgur.com/VE8yOAL.png)

![](https://i.imgur.com/pWmAH6r.png)

### Remove Linked List Elements

![](https://i.imgur.com/LyUR3wZ.png)

![](https://i.imgur.com/wHFbXVO.png)

### Remove Nth Node From End of List

![](https://i.imgur.com/5fwRLts.png)

![](https://i.imgur.com/RjNacFo.png)

###   Linked List Cycle II

![](https://i.imgur.com/C7gq3bV.png)

![](https://i.imgur.com/OYNU2CI.png)

### Linked List Cycle

![](https://i.imgur.com/Ktl3HUG.png)

![](https://i.imgur.com/f0Ul0vr.png)

### Reverse a Linked List

#### iterative
![](https://i.imgur.com/FDjlKAi.png)

#### recursive

![](https://i.imgur.com/yUlJU8z.png)

### Find the Duplicate Number

* Title:	Solving Algorithmic Problems: Find a Duplicate in an Array
  * Url:	https://medium.com/solvingalgo/solving-algorithmic-problems-find-a-duplicate-in-an-array-3d9edad5ad41

* Title:	Detect loop in linked list(floyd algo / Tortoise and hare algo) - YouTube
  * Url:	https://www.youtube.com/watch?v=zbozWoMgKW0

* Title:	Why Floyd's cycle detection algorithm works? Detecting loop in a linked list. - YouTube
  * Url:	https://www.youtube.com/watch?v=LUm2ABqAs1w

![](https://cdn-images-1.medium.com/max/800/1*cknnmTzcpaHRwgKrBB9A-A.png)

```
var findDuplicate = function(nums) {
    if(nums.length < 1) return -1;
    let slow = nums[0];
    let fast = nums[nums[0]];
    while(slow != fast) {
        slow = nums[slow];
        fast = nums[nums[fast]];
    }
    slow = 0;
    while(slow != fast){
        slow = nums[slow];
        fast = nums[fast];
    }   
    
    return slow;    
};
```

* Creating a Linked List
* Deleting a Node from a Singly Linked List
* The "Runner" Technique
* Recursive Problems