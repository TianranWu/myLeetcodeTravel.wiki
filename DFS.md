## Construct Binary Tree

    首先要知道一个结论，前序/后序+中序序列可以唯一确定一棵二叉树，所以自然而然可以用来建树。
### LC.105
[[Leetcode]](https://leetcode-cn.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)

### LC1008.
[[Leetcode]](https://leetcode-cn.com/problems/construct-binary-search-tree-from-preorder-traversal/)

## Operate on the Trees
### LC94. Binary Tree Inorder Traversal
[[Leetcode](https://leetcode-cn.com/problems/binary-tree-inorder-traversal/)]  [[My solution]](https://github.com/TianranWu/myLeetcodeTravel/blob/main/LC94.%20Binary%20Tree%20Inorder%20Traversal.py)

### LC226. Invert Binary Tree
Be careful for the **Order** and the left/right Null node.
[[Leetcode](https://leetcode-cn.com/problems/invert-binary-tree/)]   [[My solution](https://github.com/TianranWu/myLeetcodeTravel/blob/main/LC226.%20Invert%20Binary%20Tree.py)]
![](https://assets.leetcode.com/uploads/2021/03/14/invert1-tree.jpg)

### LC100,101. Same Tree,Symmetric Tree
[[Leetcode](https://leetcode-cn.com/problems/symmetric-tree/)]  [[My solution](https://github.com/TianranWu/myLeetcodeTravel/blob/main/LC101.%20Symmetric%20Tree.py)]

LC100: Compare every node1.right with node2.right, node1.left with node2.left.

LC101: Compare every right.left with left.right, ....

Useful tips: `node1 is node2` is almost the same as `node1 == node2 == None`.



