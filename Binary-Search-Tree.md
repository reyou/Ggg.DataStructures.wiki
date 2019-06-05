### Serialize and Deserialize N-ary Tree

![](https://i.imgur.com/QLEwv9t.png)

![](https://i.imgur.com/7Mdn5ww.png)

### Encode N-ary Tree to Binary Tree

![](https://i.imgur.com/PfcBqeQ.png)

![](https://i.imgur.com/eguq34M.png)

### Maximum Depth of N-ary Tree

![](https://i.imgur.com/NCs0i3r.png)

![](https://i.imgur.com/njwEklB.png)

### N-ary Tree Level Order Traversal

![](https://i.imgur.com/t1myA4h.png)

![](https://i.imgur.com/p5Z74WB.png)

### Traverse the tree

![](https://i.imgur.com/2kxaJuU.png)

### Convert Binary Search Tree to Sorted Doubly Linked List

![](https://i.imgur.com/4jA0V6H.png)

![](https://i.imgur.com/oh5JOrq.png)

### Find the rightmost cousin of a binary tree

* Title:	Find the rightmost cousin of a binary tree - Algorithms and Problem SolvingAlgorithms and Problem Solving
  * Url:	http://www.zrzahid.com/find-the-rightmost-cousin-of-a-binary-tree/

![](https://i.imgur.com/EUOoZwR.png)

![](https://i.imgur.com/bUANdCU.png)

### Convert Sorted Array to Binary Search Tree

![](https://i.imgur.com/TeiybfN.png)

```
var sortedArrayToBST = function(nums) {
    let root = resolve(nums, 0, nums.length - 1);
    return root;
};

function resolve(nums, left, right) {
    if (left > right) {
        return null;
    }
    let mid = left + Math.floor((right - left) / 2);
    let root = new TreeNode(nums[mid]);

    root.left = resolve(nums, left, mid - 1);
    root.right = resolve(nums, mid + 1, right);

    return root;
}
```


### Determine if a binary tree is height-balanced

**The depth of the two sub-trees of every node never differ by more than 1**.   
We can also validate the tree recursively according to this rule.

![](https://i.imgur.com/ftt6nHJ.png)

```
var isBalanced = function(root) {
    if (!root) return true;
    let leftCount = getHeight(root.left);
    let rightCount = getHeight(root.right);
    result = Math.abs(leftCount - rightCount) < 2;
    if (result && isBalanced(root.left) && isBalanced(root.right)) {
        return true;
    }
    return false;
};

function getHeight(node) {
    if (node == null) {
        return 0;
    }
    return 1 + Math.max(getHeight(node.left), getHeight(node.right));
};
```

### Lowest Common Ancestor of a Binary Search Tree

![](https://i.imgur.com/8DMCDsC.png)

```
var lowestCommonAncestor = (root, p, q) => {
  // Lowest Common Ancestor bigger than both p and q so we move left
  if (p.val < root.val && q.val < root.val) {
    return lowestCommonAncestor(root.left, p, q);
  }
  // Lowest Common Ancestor small than both p and q so we move right
  if (p.val > root.val && q.val > root.val) {
    return lowestCommonAncestor(root.right, p, q);
  }
  return root;
};
```

### Binary Search Tree

Usually, if you want to store data in **order and need several operations**, such as search, insertion or deletion, at the same time, a BST might be a good choice.

![](https://i.imgur.com/sB1koEG.png)

### Deletion in a BST

For the implementation above, similar to the recursion solution of the search operation, the **time complexity is O(h)** in the worst case. And according to the **depth of recursion, the space complexity is also O(h) in the worst case**.

We can also represent the complexity using the total number of nodes N. 
The time complexity and space complexity will be **O(logN) in the best case but O(N) in the worse case**.

If you can try to implement the strategy **iteratively**, you will reduce the space complexity to O(1).

There are three possible situations here :

1. **Node is a leaf**, and one could delete it straightforward : node = null.
1. **Node is not a leaf and has a right child**. Then the node could be replaced by its **successor (the next)** which is somewhere lower in the right sub-tree. Then one could proceed down recursively to delete the successor.
1. **Node is not a leaf, has no right child and has a left child**. That means that its successor is somewhere upper in the tree but we don't want to go back. Let's use the **predecessor (previous)** here which is somewhere lower in the left sub-tree. The node could be replaced by its predecessor and then one could proceed down recursively to delete the predecessor.

* To find a successor (+1), go to the right once and then as many times to the left as you could.
* To find a predecessor (-1), go to the left once and then as many times to the right as you could.

![](https://i.imgur.com/XM9HMNN.png)

```
var deleteNode = function(root, key) {
  if (root == null) {
    return null;
  }
  // search left
  if (key < root.val) {
    root.left = deleteNode(root.left, key);
  }
  // search right
  else if (key > root.val) {
    root.right = deleteNode(root.right, key);
  }
  // target found
  else {
    // target is a leaf (dead end node)
    if (root.left == null && root.right == null) {
      root = null;
    }
    // target has right child
    else if (root.right) {
      let successor = function(root2) {
        let temp = root2.right;
        while (temp.left) {
          temp = temp.left;
        }
        return temp.val;
      };
      root.val = successor(root);
      root.right = deleteNode(root.right, root.val);
    }
    // target has left child
    else {
      let predecessor = function(root2) {
        let temp = root2.left;
        while (temp.right) {
          temp = temp.right;
        }
        return temp.val;
      };
      root.val = predecessor(root);
      root.left = deleteNode(root.left, root.val);
    }
  }
  return root;
};
```

### Insert into a Binary Search Tree

The time complexity of the insertion operation is the same with search operation which is O(h). Or O(N) in the worst case and O(logN) ideally if the tree is well organized.

The space complexity of the recursion solution is O(h) as well. In other word, O(N) in the worst case and O(logN) ideally. **If you implement the algorithm iteratively, the space complexity can be O(1).**

```
var insertIntoBST = function(root, val) {
    if(val < root.val) {
        if(root.left) {
            insertIntoBST(root.left, val);
        }
        else {
            root.left = new TreeNode(val);
        }
    }
    else {
        if(root.right) {
            insertIntoBST(root.right, val);
        }
        else {
            root.right = new TreeNode(val);
        }
    }
    return root;
};
```
```
var insertIntoBST = function(root, val) {
    if (!root) {
        return new TreeNode(val);
    }
    if (val > root.val) {
        root.right = insertIntoBST(root.right, val);
    } else {
        root.left = insertIntoBST(root.left, val);
    }
    return root;
};
```

### Search in a Binary Search Tree

![](https://i.imgur.com/4zMq2hg.png)

#### Recursive
```
var searchBST = function(root, val) {
    if (!root) {
        return null;
    }
    if (root.val == val) {
        return root;
    }
    if(val < root.val) {
        return searchBST(root.left, val);
    }
    return searchBST(root.right, val);
};
```
#### Iterative

```
class Solution {
    public TreeNode searchBST(TreeNode root, int target) {
        TreeNode cur = root;
        while (cur != null && cur.val != target) {
            if (target < cur.val) {
                cur = cur.left;
            } else {
                cur = cur.right;
            }
        }
        return cur;
    }
}
```

### Binary Search Tree Iterator

![](https://i.imgur.com/GClwV7p.png)

```
var BSTIterator = function(root) {
    this.stack = [];
    this.smallest = null;
    let temp = root;
    while (temp) {
        this.stack.push(temp);
        this.smallest = temp.val;
        temp = temp.left;
    }
};

BSTIterator.prototype.next = function() {
    if (this.stack.length > 0) {
        let node = this.stack.pop();
        this.smallest = node.val;
        let temp = node.right;
        while (temp) {
            this.stack.push(temp);
            temp = temp.left;
        }
    }
    return this.smallest;
};

BSTIterator.prototype.hasNext = function() {
    return this.stack.length > 0;
};
```

### Inorder Successor in BST

![](https://i.imgur.com/00MdoBn.png)

**Basic (In-order with Extra Space)**

```
var inorderSuccessor = function(root, p) {
    let arr = [];
    build(root, arr);
    for (let i = 0; i < arr.length; i++) {
        if (arr[i].val == p.val) {
            if (i + 1 < arr.length) {
                return arr[i + 1];
            }
        }
    }
    return null;
};

function build(root, arr) {
    if (!root) return arr;
    build(root.left, arr);
    arr.push(root);
    build(root.right, arr);
    return arr;
}
```

**Advanced**

```
var inorderSuccessor = function(root, p) {
    if (p.right) {
        // element is most left of the right sub-tree
        let subRoot = p.right;
        while (subRoot.left) {
            subRoot = subRoot.left;
        }
        return subRoot;
    } else {
        // element is last "left turned" node
        let lastLeft = null;
        let subRoot = root;
        while (subRoot && (subRoot.val != p.val)) {
            if (p.val < subRoot.val) {
                // turning left
                lastLeft = subRoot;
                subRoot = subRoot.left;
            } else {
                // turning right
                subRoot = subRoot.right;
            }
        }
        return lastLeft;
    }
};
```

### Validate Binary Search Tree

![](https://i.imgur.com/IrrJ02r.png)

In the tree below, each node meets the condition that the node contains a value larger than its left child and smaller than its right child hold, and yet it is not a BST: the value 5 is on the right subtree of the node containing 20, a violation of the BST property.

![](https://i.imgur.com/AvNXFic.png)

**Recursive**

```
var isValidBST = function(root) {
    let min = -9999999999
    let max = 9999999999
    let result = resolve(root, min, max);
    return result;
};

function resolve(root, min, max) {
    if(!root) {
        return true;
    }
    if(root.val <= min || root.val >= max) {
        return false;
    }
    let isValidL = resolve(root.left, min, root.val);
    let isValidR = resolve(root.right, root.val, max);
    return isValidL && isValidR;
}
```

**Inorder traversal**

```
class Solution {
  public boolean isValidBST(TreeNode root) {
    Stack<TreeNode> stack = new Stack();
    double inorder = - Double.MAX_VALUE;

    while (!stack.isEmpty() || root != null) {
      while (root != null) {
        stack.push(root);
        root = root.left;
      }
      root = stack.pop();
      // If next element in inorder traversal
      // is smaller than the previous one
      // that's not BST.
      if (root.val <= inorder) return false;
      inorder = root.val;
      root = root.right;
    }
    return true;
  }
}
```

***

Like a normal binary tree, we can traverse a BST in **preorder, inorder, postorder or level-order**. 

However, **it is noteworthy that inorder traversal in BST will be in ascending order. Therefore, the inorder traversal is the most frequent used traversal method of a BST**.

* Title:	Binary Tree Inorder Traversal - LeetCode
  * Url:	https://leetcode.com/problems/binary-tree-inorder-traversal/

***
* https://en.wikipedia.org/wiki/Binary_search_tree
***


### Binary Tree Level Order Traversal

![](https://i.imgur.com/7Gkmjmm.png)

![](https://i.imgur.com/h4j901X.png)


### Binary Tree Inorder Traversal (Recursive and Traversal)

![](https://i.imgur.com/wqCQvjR.png)

***

A Binary Search Tree is a special form of a binary tree. The value in each node must be greater than (or equal to) any values in its left subtree but less than (or equal to) any values in its right subtree.


