* Hash Tables
* Arraylist & Resizable Arrays
* StringBuilder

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