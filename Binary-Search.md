### Two Sum II - Input array is sorted
```
var twoSum = function(numbers, target) {
  let left = 0;
  let right = numbers.length - 1;
  while (left < right) {
    let mid = left + Math.floor((right - left) / 2);
    if (numbers[left] + numbers[right] == target) {
      return [left + 1, right + 1];
    } else if (numbers[left] + numbers[right] < target) {
      left++;
    } else {
      right--;
    }
  }
  return [-1, -1];
};
console.log(twoSum([3, 24, 50, 79, 88, 150, 345], 200));
```

### Intersection of Two Arrays II
```
var intersect = function(nums1, nums2) {
  nums1 = nums1.sort((a, b) => a - b);
  nums2 = nums2.sort((a, b) => a - b);
  let results = [];
  let i = 0;
  let j = 0;
  while (i < nums1.length && j < nums2.length) {
    if (nums1[i] == nums2[j]) {
      results.push(nums1[i]);
      i++;
      j++;
    } else if (nums1[i] < nums2[j]) {
      i++;
    } else {
      j++;
    }
  }
  return results;
};
```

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