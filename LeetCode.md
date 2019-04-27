* Title:	Find Minimum in Rotated Sorted Array - LeetCode
  * Url:	https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/solution/

**Formula**: If a sorted array is shifted, if you take the middle, if middle is less than [right] (last), then minimum will be on the left side, otherwise it will be on the right side.

* * * 

* Title:	Search in Rotated Sorted Array - LeetCode
  * Url:	https://leetcode.com/problems/search-in-rotated-sorted-array/

**Formula**: If a sorted array is shifted, if you take the middle, **always one side will be sorted**. Take the recursion according to this rule. So, check if target is on sorted side, if yes, recurse on that side, if not, recurse on other side.