# BFS

``` python
while len(stack) != 0:
    for node in stack:
        for value in branches:
             if SOMETHING1:
                  nq.add(SOMETHING2)
                        
    stack = nq
    nq = set()
```

## 二叉树的层级优先遍历

构造辅助que，que.pop()同时push every neighbor in que，直到nothing in que。

![二叉树层序遍历](https://tva1.sinaimg.cn/large/008eGmZEly1gnad5itmk8g30iw0cqe83.gif)

``` python
def levelOrder(self, root: TreeNode) -> List[List[int]]:
    if root is None:
        return [] # 这里也要注意，对空，特别是第一个空的处理

    results = []

    from collections import deque
    que = deque([root])

    while que:
        size = len(que) # 这里要注意，因为下面又要进队又要出队，所以记录下size，只处理队里前size个（原本就有的元素）即可。新进元素不在本次进行操作。
        result = []
        for _ in range(size):
            cur = que.popleft()
            result.append(cur.val)
            
            if cur.left:
                que.append(cur.left)
            if cur.right:
                que.append(cur.right)

        results.append(result)
    return results
```

### LC279. Perfect Squares
[[Leetcode](https://leetcode.com/problems/perfect-squares/)]

把一个数按加法分解，使得加数全是平方数。求最小加数个数。如：`12 = 4+4+4`，所以返回`3`。

类似问题还有硬币问题：你有`m`种硬币,面额分别为`1,4,9,16,...`你需要购买一个价格为`n`的商品,问最少花费几枚硬币。

#### 解法：

可以用动态规划或者BFS。

##### 动态规划：

时间复杂度：O(\sqrt(n)n)

[背包解法](https://github.com/TianranWu/myLeetcodeTravel/wiki/DynamicP#%E5%AE%8C%E5%85%A8%E5%B9%B3%E6%96%B9%E6%95%B0perfect-squares)

##### BFS：

快。把12想成中心节点，进栈，遍历栈，每次处理都使栈内数值减去所有平方数（小于零的放弃），depth+1，更新栈。看减去这个过程中，有无结果为0的。就可以返回depth了。

##### 贪心算法:

每个数字都贪心地尝试“自己就是平方数吗？是2个平方数的和吗？是3个平方数的和吗？...”这样比BFS的全面搜索要快很多。而且因为存在数学定理“[四平方和定理](https://baike.baidu.com/item/%E5%9B%9B%E5%B9%B3%E6%96%B9%E5%92%8C%E5%AE%9A%E7%90%86)”，问题规模变得很小。

``` python
ps = set([i * i for i in range(1, int(n**0.5)+1)])
def divisible(n, count):
    if count == 1: return n in ps
    for p in ps:
        if divisible(n-p, count-1):
            return True
    return False

for count in range(1, n+1):
    if divisible(n, count):
        return count
```