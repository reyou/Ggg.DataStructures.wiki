### Find the Duplicate Number
* Title:	Solving Algorithmic Problems: Find a Duplicate in an Array
  * Url:	https://medium.com/solvingalgo/solving-algorithmic-problems-find-a-duplicate-in-an-array-3d9edad5ad41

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