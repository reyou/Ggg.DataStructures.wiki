### Find Minimum in Rotated Sorted Array II

```
var findMin = function(nums) {
  let left = 0;
  let right = nums.length - 1;
  while (left < right) {
    let mid = left + Math.floor((right - left) / 2);
    if (nums[mid] > nums[right]) {
      left = mid + 1;
    } else if (nums[mid] < nums[right]) {
      right = mid;
    } else {
      right--;
    }
  }
  return nums[left];
};
console.log(findMin([3, 3, 3, 3, 3, 3, 3, 3, 1, 3]));
```

### Find Smallest Letter Greater Than Target

```
var nextGreatestLetter = function(letters, target) {
  let left = 0;
  let right = letters.length;
  while (left < right) {
    let mid = left + Math.floor((right - left) / 2);
    if (letters[mid] <= target) {
      left = mid + 1;
    } else {
      right = mid;
    }
  }
  return letters[left % letters.length];
};
```

### Pow(x, n)

```
var myPow = function(x, n) {
  let result = 1;
  if (n < 0) {
    n = -n;
    x = 1 / x;
  }
  for (let i = n; i > 0; i = Math.floor(i / 2)) {
    if (i % 2 == 1) {
      result = x * result;
    }
    x = x * x;
  }
  return result;
};
```

### Crossover Point
The point **before** which elements are **smaller than or equal to X** and **after** which elements are **greater**.

![](https://i.imgur.com/qsGfLLB.png)