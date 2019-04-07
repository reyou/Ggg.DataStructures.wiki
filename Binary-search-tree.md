* Title:	Binary Tree Inorder Traversal - LeetCode
  * Url:	https://leetcode.com/problems/binary-tree-inorder-traversal/

***
* https://en.wikipedia.org/wiki/Binary_search_tree
***

### Binary Tree Inorder Traversal
```
var inorderTraversal = function(root) {  
   let result = dfs(root, []);
    return result;
};

function dfs(root, arr){
    if(!root){
        return arr;
    }
    dfs(root.left, arr);  
    arr.push(root.val);   
    dfs(root.right, arr);   
    return arr;
}

```