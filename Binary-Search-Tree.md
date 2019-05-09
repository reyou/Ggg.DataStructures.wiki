* Title:	Binary Tree Inorder Traversal - LeetCode
  * Url:	https://leetcode.com/problems/binary-tree-inorder-traversal/

***
* https://en.wikipedia.org/wiki/Binary_search_tree
***

### Binary Tree Inorder Traversal (Recursive and Traversal)
```
var inorderTraversal = function(root) {
  let result = iterative(root);
  return result;
};

function iterative(root) {
  let stack = [];
  let results = [];

  while (true) {
    if (root != null) {
      stack.push(root);
      root = root.left;
    } else {
      if (stack.length == 0) {
        break;
      }
      let node = stack.pop();
      results.push(node.val);
      root = node.right;
    }
  }
  return results;
}

function dfs(root, arr) {
  if (!root) {
    return arr;
  }
  dfs(root.left, arr);
  arr.push(root.val);
  dfs(root.right, arr);
  return arr;
}
```

***

A Binary Search Tree is a special form of a binary tree. The value in each node must be greater than (or equal to) any values in its left subtree but less than (or equal to) any values in its right subtree.


