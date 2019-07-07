### Basic Calculator II
![](https://i.imgur.com/xguuoSK.png)
![](https://i.imgur.com/Qhkh41Q.png)

### String to Integer (atoi)
![](https://i.imgur.com/C9nsvNI.png)
![](https://i.imgur.com/vVyLaKz.png)
![](https://i.imgur.com/9x7eFQS.png)

### Container With Most Water
![](https://i.imgur.com/oUfVQBo.png)
![](https://i.imgur.com/t2Z6xk8.png)
![](https://i.imgur.com/y91SJOQ.png)

### Minimum Window Substring
![](https://i.imgur.com/SDHNuRU.png)
![](https://i.imgur.com/njmpiNO.png)
![](https://i.imgur.com/iyljvQr.png)

### Product of Array Except Self
![](https://i.imgur.com/LFapY0M.png)
![](https://i.imgur.com/rLZZn6d.png)

### Reverse Integer

![](https://i.imgur.com/1xtgXgE.png)
![](https://i.imgur.com/jYCQf8g.png)

### Best Time to Buy and Sell Stock

![](https://i.imgur.com/YXyOtZX.png)

![](https://i.imgur.com/l37MUuV.png)

![](https://i.imgur.com/ROCQ5uz.png)

### Meeting Rooms II

![](https://i.imgur.com/8nLLCnF.png)

![](https://i.imgur.com/WfSGFgg.png)

### Merge Intervals

![](https://i.imgur.com/SAGA5yo.png)

![](https://i.imgur.com/Xl8XFSm.png)

### Maximum Subarray (Kadane's algorithm)

![](https://i.imgur.com/qC3oO3n.png)

![](https://i.imgur.com/GqLYPlL.png)

### Trapping Rain Water

![](https://i.imgur.com/EJWJvs1.png)

![](https://i.imgur.com/3c5YmC3.png)

### 3Sum  

![](https://i.imgur.com/S2m8qxk.png)

![](https://i.imgur.com/3oOuoVx.png)

### Move Zeroes

![](https://i.imgur.com/4Xwbgde.png)

```
var moveZeroes = function(nums) {
    let left = 0;
    let right = 1;
    if(nums.length < 2) return;  
    while(right < nums.length) {
        if(nums[right] != 0) {
            while(nums[left] != 0 && left < right) {
                left++;               
            }
            let temp = nums[left];
            nums[left] = nums[right];            
            nums[right] = temp;
        }
        right++;
    }
};
```

### Remove Duplicates from Sorted Array

![](https://i.imgur.com/XPgb1Kd.png)

```
var removeDuplicates = function(nums) {
    let left = 0;
    let right = 1;
    while(right < nums.length) {
        if(nums[left] != nums[right]) {            
            left++;
            nums[left] = nums[right];
        }                
        right++;
    }
    return left + 1;
};
```

### Rotate Array

![](https://i.imgur.com/TXQIIVM.png)

```
var rotate = function(nums, k) {
  let last = nums[nums.length - 1];
  let turn = k % nums.length;
  while (turn > 0) {
    for (let i = nums.length - 1; i > 0; i--) {
      nums[i] = nums[i - 1];
    }
    nums[0] = last;
    turn--;
    last = nums[nums.length - 1];
  }
  return nums;
};
```
```
var rotate = function(nums, k) {
  k = k % nums.length;
  let count = 0;
  for (let startIndex = 0; count < nums.length; startIndex++) {
    let currentIndex = startIndex;
    let prevValue = nums[startIndex];
    do {
      let nextIndex = (currentIndex + k) % nums.length;
      let temp = nums[nextIndex];
      nums[nextIndex] = prevValue;
      prevValue = temp;
      currentIndex = nextIndex;
      count++;
    } while (currentIndex != startIndex);
  }
  return nums;
};
console.log(rotate([1, 2, 3, 4, 5, 6], 2));
```


### Minimum Size Subarray Sum

![](https://i.imgur.com/uRvtgXQ.png)

```
var minSubArrayLen = function(s, nums) {
  let left = 0;
  let right = 0;
  let total = 0;
  let max = 9999999;
  while (right < nums.length) {
    total = total + nums[right];
    if (total >= s) {
      while (total >= s) {
        if (right - left + 1 < max) {
          max = right - left + 1;
        }
        total = total - nums[left];
        left++;
      }
    }
    right++;
  }
  if(max == 9999999) return 0;
  return max;
};
console.log(minSubArrayLen(7, [2, 3, 1, 2, 4, 3]));
```


### Two Sum II - Input array is sorted

![](https://i.imgur.com/gm5R4jJ.png)

```
/**
 * @param {number[]} numbers
 * @param {number} target
 * @return {number[]}
 */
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


### Longest Common Prefix (LCP array)

![](https://i.imgur.com/nc4bBnF.png)

```
var longestCommonPrefix = function(strs) {
  if (strs.length == 0) {
    return "";
  }
  if (strs.length == 1) {
    return strs[0];
  }
  // ["flower","flow","flight"]
  let result = "";
  let limit = strs.length;
  let charIndex = 0;
  while (true) {  
    let prev = strs[0][charIndex];
    for (let i = 1; i < limit; i++) {
      if (charIndex == strs[i].length) {
        return result;
      }
      let curr = strs[i][charIndex];
      if (prev != curr) {
        return result;
      }
    }
    result += prev;
    charIndex++;
  }
};
```

### Implement strStr() - Knuth–Morris–Pratt (KMP) Pattern Matching Substring Search - First Occurrence Of Substring

```
var strStr = function(haystack, needle) {
  // haystack = "llo", needle = "ll" (0)
  // haystack = "hello", needle = "ll" (2)
  // haystack = "aaaaa", needle = "bba" (-1)
  let p1 = 0;
  let p2 = 0;
  if (needle.length == 0) {
    return 0;
  }
  while (p1 < haystack.length) {
    if (haystack[p1] == needle[p2]) {
      p2++;
    } else {
      p1 = p1 - p2;
      p2 = 0;
    }
    p1++;
    if (p2 == needle.length) {
      // full match
      return p1 - p2;
    }
  }
  return -1;
};

console.log(strStr("mississippi", "issip"));

```


### Add Binary

![](https://i.imgur.com/czuEzuj.png)

```
var addBinary = function(a, b) {
  let p1 = a.length - 1;
  let p2 = b.length - 1;
  let result = "";
  let carry = 0;
  while (p1 >= 0 || p2 >= 0) {
    let aVal = 0;
    let bVal = 0;
    if (p1 >= 0) {
      aVal = a[p1];
      p1--;
    }
    if (p2 >= 0) {
      bVal = b[p2];
      p2--;
    }
    let temp = parseInt(aVal) + parseInt(bVal) + carry;
    let rem = temp % 2;
    result = rem + result;
    if (temp >= 2) {
      carry = 1;
    } else {
      carry = 0;
    }
  }
  if (carry > 0) {
    result = carry + result;
  }
  return result;
};
console.log(addBinary("1010", "1011"));
```


### Pascal's Triangle

![](https://i.imgur.com/tUT71yP.png)

```
/**
 * @param {number} numRows
 * @return {number[][]}
 */
var generate = function(numRows) {
    if (numRows == 0) {
        return [];
    }
    let result = [];
    for (let i = 0; i < numRows; i++) {
        result[i] = [];
    }
    result[0][0] = 1;
    resolve(numRows, result, 1);
    return result;
};

function resolve(num, arr, current) {
    if (current == num) {
        return arr;
    }
    arr[current][0] = 1;
    arr[current][current] = 1;
    for (let i = 1; i < current; i++) {
        arr[current][i] = arr[current - 1][i - 1] + arr[current - 1][i];
    }
    resolve(num, arr, current + 1);
}
```

### Spiral Matrix

![](https://i.imgur.com/Fr3Iiqa.png)

```
/**
 * @param {number[][]} matrix
 * @return {number[]}
 */
var spiralOrder = function(matrix) {
  if (matrix.length == 0) {
    return [];
  }
  let result = [];
  let rowStart = 0;
  let rowEnd = matrix.length - 1;
  let colStart = 0;
  let colEnd = matrix[0].length - 1;
  while (true) {
    // top
    for (let i = colStart; i <= colEnd; i++) {
      result.push(matrix[rowStart][i]);
    }
    rowStart++;
    if (rowStart > rowEnd) {
      return result;
    }
    // right
    for (let i = rowStart; i <= rowEnd; i++) {
      result.push(matrix[i][colEnd]);
    }
    colEnd--;
    if (colEnd < colStart) {
      return result;
    }
    // bottom
    for (let i = colEnd; i >= colStart; i--) {
      result.push(matrix[rowEnd][i]);
    }
    rowEnd--;
    if (rowEnd < rowStart) {
      return result;
    }
    // left
    for (let i = rowEnd; i >= rowStart; i--) {
      result.push(matrix[i][colStart]);
    }
    colStart++;
    if (colStart > colEnd) {
      return result;
    }
  }
  return result;
};
console.log(
  spiralOrder([[2, 3, 4], [5, 6, 7], [8, 9, 10], [11, 12, 13], [14, 15, 16]])
);
console.log(spiralOrder([[7], [9], [6]]));
console.log(spiralOrder([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]]));
console.log(spiralOrder([[1, 2, 3], [4, 5, 6], [7, 8, 9]]));
```

### Diagonal Traverse

![](https://i.imgur.com/WJavtFJ.png)

```
var findDiagonalOrder = function(matrix) {
  if (matrix.length == 0) {
    return [];
  }
  let row = 0;
  let col = 0;
  let max_row = matrix.length - 1;
  let max_col = matrix[0].length - 1;
  let result = [];
  for (let i = 0; i < matrix.length * matrix[0].length; i++) {
    result[i] = matrix[row][col];
    if ((row + col) % 2 == 0) {
      // move up row--,col++
      // Ex: [0,0], [1,1], [2, 0], [2,2]
      if (col == max_col) {
        row++;
      } else if (row == 0) {
        col++;
      } else {
        row--;
        col++;
      }
    } else {
      // move down row++,col--
      if (row == max_row) {
        col++;
      } else if (col == 0) {
        row++;
      } else {
        row++;
        col--;
      }
    }
  }

  return result;
};

console.log(findDiagonalOrder([]));
console.log(findDiagonalOrder([[1, 2, 3], [4, 5, 6], [7, 8, 9]]));
```

### Plus One

![](https://i.imgur.com/YCUJszT.png)

```
var plusOne = function(digits) {
    for(let i = digits.length - 1; i > -1; i--) {
        if(digits[i] < 9) {
            digits[i] = digits[i] + 1;
            return digits;
        }
        digits[i] = 0;
    }
    let digits2 = [];
    digits2[0] = 1;
    return digits2.concat(digits);
};
```