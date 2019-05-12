### Kth Largest Element in a Stream

![](https://i.imgur.com/GptDfzB.png)

```
var KthLargest = function(k, nums) {
  this.sorted = nums.sort((a, b) => a - b);
  this.k = k;
};

KthLargest.prototype.add = function(val) {
  let left = 0;
  let right = this.sorted.length - 1;
  let insertIndex = left;
  while (left <= right) {
    let mid = left + Math.floor((right - left) / 2);
    if (val > this.sorted[mid]) {
      left = mid + 1;
      insertIndex = mid + 1;
    } else if (val < this.sorted[mid]) {
      right = mid - 1;
      insertIndex = mid;
    } else {
      // we found target
      insertIndex = mid;
      break;
    }
  }
  this.sorted.splice(insertIndex, 0, val);
  return this.sorted[this.sorted.length - this.k];
};

let item1 = new KthLargest(3, [4, 5, 8, 2]);
console.log(item1.add(3));
console.log(item1.add(5));
console.log(item1.add(10));
console.log(item1.add(9));
console.log(item1.add(4));
```

### Find the Duplicate Number

Input: [3,1,3,4,2]  
Output: 3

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

### Median of Two Sorted Arrays (Hard)

```
var findMedianSortedArrays = function(nums1, nums2) {
  if (nums1.length > nums2.length) {
    return findMedianSortedArrays(nums2, nums1);
  }
  let x = nums1.length;
  let y = nums2.length;

  let low = 0;
  let high = x;
  while (low <= high) {
    let partitionX = Math.floor((low + high) / 2);
    let partitionY = Math.floor((x + y + 1) / 2) - partitionX;

    let maxLeftX = partitionX == 0 ? -999999 : nums1[partitionX - 1];
    let minRightX = partitionX == x ? 999999 : nums1[partitionX];

    let maxLeftY = partitionY == 0 ? -999999 : nums2[partitionY - 1];
    let minRightY = partitionY == y ? 999999 : nums2[partitionY];

    if (maxLeftX <= minRightY && maxLeftY <= minRightX) {
      if ((x + y) % 2 == 0) {
        return (
          (Math.max(maxLeftX, maxLeftY) + Math.min(minRightX, minRightY)) / 2
        );
      } else {
        return Math.max(maxLeftX, maxLeftY);
      }
    } else if (maxLeftX > minRightY) {
      // move left
      high = partitionX - 1;
    } else {
      // move right
      low = partitionX + 1;
    }
  }
};
let nums1 = [1, 3];
let nums2 = [2];
console.log(findMedianSortedArrays(nums1, nums2));

```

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

### Intersection of Two Arrays

* Each element in the result must be unique.
* The result can be in any order.

Input: nums1 = [4,9,5], nums2 = [9,4,9,8,4]  
Output: [9,4]

```
var intersection = function(nums1, nums2) {
    nums1 = nums1.sort();
    nums2 = nums2.sort();    
    let results = [];
    let lastFound = 0;
    for(let i = 0; i < nums1.length; i++) {
        for(let j = lastFound; j < nums2.length; j++) {            
            if(nums1[i] === nums2[j]) {
                lastFound = j;
                if(results.indexOf(nums1[i]) == -1) {
                    results.push(nums1[i]);
                }
            }
        }
    }
    return results;
};
```

### Intersection of Two Arrays II

* Each element in the result should appear as many times as it shows in both arrays.
* The result can be in any order.

Input: nums1 = [4,9,5], nums2 = [9,4,9,8,4]   
Output: [4,9]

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

### Find Minimum in Rotated Sorted Array

Input: [3,4,5,1,2] 
Output: 1

Input: [4,5,6,7,0,1,2]
Output: 0

```
var findMin = function(nums) {
  let left = 0;
  let right = nums.length - 1;
  let result = resolve(nums, left, right);
  return result;
};

function resolve(nums, left, right) {  
  let min = Math.min(nums[left], nums[right]);
  while (left <= right) {
    let mid = left + Math.floor((right - left) / 2);
    if (nums[mid] < nums[mid - 1]) {
      return nums[mid];
    } else {
      if (nums[mid] < nums[right]) {
        // min is on the left
        right = mid - 1;
      } else {
        // min is on the right
        left = mid + 1;
      }
    }
  }
  return min;
}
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