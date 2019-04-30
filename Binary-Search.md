### Find Smallest Letter Greater Than Target

```
var nextGreatestLetter = function(letters, target) {
  let left = 0;
  let right = letters.length - 1;
  if (target.charCodeAt(0) < letters[0].charCodeAt(0)) {
    return letters[0];
  }
  if (target.charCodeAt(0) > letters[right].charCodeAt(0)) {
    return letters[0];
  }

  while (left <= right) {
    let mid = left + Math.floor((right - left) / 2);
    if (letters[mid] == target) {
      if (mid + 1 <= letters.length - 1 && letters[mid + 1] != target) {
        return letters[mid + 1];
      }
      // move right
      left = mid + 1;
    } else if (target.charCodeAt(0) < letters[mid].charCodeAt(0)) {
      right = mid - 1;
    } else {
      left = mid + 1;
    }
  }
  if (left > letters.length - 1) return letters[0];
  return letters[left];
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