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

Do the inversion at the `node` level, regardless of `node.left` or `node.right == None` or not. They can be None, but they still can invert!!!

Pre-order, post-order are ok. In-order no!

[[Leetcode](https://leetcode-cn.com/problems/invert-binary-tree/)]   [[My solution](https://github.com/TianranWu/myLeetcodeTravel/blob/main/LC226.%20Invert%20Binary%20Tree.py)]
![](https://assets.leetcode.com/uploads/2021/03/14/invert1-tree.jpg)

### LC100,101. Same Tree,Symmetric Tree
[[Leetcode](https://leetcode-cn.com/problems/symmetric-tree/)]  [[My solution](https://github.com/TianranWu/myLeetcodeTravel/blob/main/LC101.%20Symmetric%20Tree.py)]

### LC100: Compare every node1.right with node2.right, node1.left with node2.left.

### LC101: Compare every right.left with left.right, ....

Useful tips: `node1 is node2` is almost the same as `node1 == node2 == None`.

## ALL PATHS

### 257. Binary Tree Paths

### 113. Path Sum II

### 1022. Sum of Root To Leaf Binary Numbers

打印paths。

``` python
        reses = []
        def dfs(node, s):
            if node is None:
                return True
            
            s.append(node.val)
            left = dfs(node.left, s[:])
            right = dfs(node.right, s[:])
            if not node.left and not node.right: # 这里一定要包进去append和pop的逻辑里
                reses.append(s[:])
            s.pop()
            
        dfs(root, [])
     
        return reses
```

但是here用字符串就**不需要pop**。

```python
        def dfs(node, res):
            if not node:
                return True
            else:
                res = res + str(node.val) 
                left = dfs(node.left, res + '->')
                right = dfs(node.right, res +'->')
                # print(res)
                if left and right:
                    reses.append(res)
```


##Binary Search Tree

### LC530. Min Absolute Difference Between Neighbor Nodes
[[Leetcode](https://leetcode.com/problems/minimum-absolute-difference-in-bst/)]

Here `pre` is given value inside the `in-order` function, so errors will raise.

Solutions: 
1. `nonlocal` inside the function (must be pre-difined out!!!)
2. `pre` -> `self.pre`

``` python
def getMinimumDifference(self, root: Optional[TreeNode]) -> int:
        pre = None
        result = float('inf')
        def in_order(node):
            nonlocal pre
            nonlocal result
            if node is None:
                return
            else:
                in_order(node.left)
                # print(node.val)
                if pre != None:
                    result = min(result, abs(node.val-pre))
                pre = node.val
                in_order(node.right)
                
        in_order(root)
        return result
```

### LC501. Fine Model in BST
When it comes to BST, we use in-order traversal.

There could be several model of a same maxcount. So every time when we update the maxcount, the previous `result` list should be `clear()`ed.
 
```python
def findMode(self, root: Optional[TreeNode]) -> List[int]:

    maxcount = 1
    count = 1
    pre = None
    result = []

    def inorder(node):
        nonlocal pre
        nonlocal count
        nonlocal maxcount

        if node == None:
            return
        else:

            inorder(node.left)

            if pre == None:
                result.append(node.val)

            if pre != None:
                if pre == node.val:
                    count += 1
                else:
                    count = 1

                if count > maxcount:
                    result.clear()
                    result.append(node.val)
                    maxcount = count
                elif count == maxcount:
                    result.append(node.val)

            pre = node.val

            inorder(node.right)

    inorder(root)
    return result
```

### LC701 Insert into a BST

[Leetcode](https://leetcode.com/problems/insert-into-a-binary-search-tree/)

dfs内部返回值的统一！！！返回`node`，下面也要返回`node`.

这里dfs每次都只有left或right一边会被更新。

- 走到最底层的那个空节点，便会经历上面的步骤：新建`node`,`return node`。
- 非最底层，（因为`val > node.val`和`val < node.val`只有一个会被满足），因此，接下来的就直接进行满足条件的支路下的赋值操作，更新`node.right` or `node.left`, 再`return node`。node值被层层的反馈上去，最后return回已经更新完毕的根节点。

```python
def insertIntoBST(self, root, val):
        """
        :type root: TreeNode
        :type val: int
        :rtype: TreeNode
        """
        
        def dfs(node):
            if node == None:
                node = TreeNode(val = val)
                return node
            else:
                if val > node.val:
                    node.right = dfs(node.right)
                if val < node.val:
                    node.left = dfs(node.left)
                return node 
        
        return dfs(root)
```
