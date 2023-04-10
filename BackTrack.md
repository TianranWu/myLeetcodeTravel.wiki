回溯法：一种通过探索所有可能的候选解来找出所有的解的算法。如果候选解被确认不是一个解（或者至少不是最后一个解），回溯算法会通过在上一步进行一些变化抛弃该解，即回溯并且再次尝试。

回溯要明确**DFS的三个要素**，以及**剪枝**这两个部分。

Template:
```python
void backtracking(参数) {
    if (终止条件) {
        存放结果;
        return;
    }

    for (选择：本层集合中元素（树中节点孩子的数量就是集合的大小）) {
        处理节点;
        backtracking(路径，选择列表); // 递归
        回溯，撤销处理结果
    }
}
```

### LC17. Phone number 
[[My solution](https://github.com/TianranWu/myLeetcodeTravel/blob/main/LC17.%20PhoneNumber.py)]

### LC22. Generate Parentheses
[[My solution](https://github.com/TianranWu/myLeetcodeTravel/blob/main/LC22.%20Generate%20Parentheses.py)]

DFS部分：

- 状态：括号不断叠加后的字符串，可能需要参量辅助记录有几个左括号，几个右括号
- 子状态：每一层的可选状态，两个，左括号，右括号
- 结束态：左括号用完，右括号用完


剪枝部分：

- 添加右括号不得超过左括号的数目
- 左括号最多只有n个


### LC56. Permutations
[[Leetcode](https://leetcode.com/problems/permutations/)]

DFS Part:

- State: A list `result`, which records the already added number
- Substate: in every layer we have `len(nums)` choices
- End: Length of the result equals `len(nums)`

Prune Part:

- The newly added number should not be overlapping with the existed number in `result`

### LC93. Restore IP Addresses

```python
class Solution:
    def restoreIpAddresses(self, s: str) -> List[str]:
        res=[]
        reses = []
        def backtrack(k, start):
            if k == 3:
                left_len = len(s) - start
                if left_len > 0 and left_len <= 3: 
                    if left_len >= 2 and s[start] == '0': 
                        pass
                    elif left_len == 3 and s[start:] > "255": 
                        pass
                    else:
                        res.append(s[start:])
                        str_res = '.'.join(res)
                        reses.append(str_res)
                        res.pop()
                return

            for i in range(1,4): # 前三段
                if start+i>=len(s): continue # 留一个 不取完
                if i == 3 and s[start:start+i] > "255": continue
                if i >=2 and s[start] == '0': continue

                res.append(s[start:start+i])
                backtrack(k+1, start+i)
                res.pop()
        backtrack(0,0)
        return reses
```

### LC638. Shopping Offers
[[Leetcode](https://leetcode.com/submissions/detail/576296561/)] [[My solution](https://github.com/TianranWu/myLeetcodeTravel/blob/main/LC638.%20Shopping%20Offers.py)]
- n items to sell, each has a `price`. 
- `special` sale
- total `needs`

Hint:
- The sale is cheaper? Or it is a fake SALE? Check and filter it! 
- For every special sale list, if we actually use it, then we will have an updated needs `new_needs`, and the price will also be updated like: `min_price = min(dfs(new_needs) + cur_special_sale_price, min_price)`

### LC129. Sum root to leaf numbers

我最开始用列表把数字存起来的。但是列表转int有点不好转，费时间还。一看别人，好家伙，人家都是直接10*之前数字+当前数字

### 131. Palindrome Partitioning 

[Leetcode][[My solution](https://github.com/TianranWu/myLeetcodeTravel/blob/main/LC131.%20Palindrome%20Partitioning.py)]

You have to use DP and backtrack. Dp is to remember whether `s[start+1, end-1]` is Palindrome. If it is, then plus a `s[start] == s[end]` you will get another Palindrome. Be careful when the length is `<=2`.

### LC491. Increasing Subsequences

使用Set()去重：

**深度遍历中每一层都会有一个全新的usage_list用于记录本层元素是否重复使用**

```python
def backtracking(self, nums: List[int], start_index: int):
        # 收集结果，同78.子集，仍要置于终止条件之前
        if len(self.path) >= 2:
            # 本题要求所有的节点
            self.paths.append(self.path[:])
        
        # Base Case（可忽略）
        if start_index == len(nums):
            return

        # 单层递归逻辑
        # 深度遍历中每一层都会有一个全新的usage_list用于记录本层元素是否重复使用
        usage_list = set()
        # 同层横向遍历
        for i in range(start_index, len(nums)):
            # 若当前元素值小于前一个时（非递增）或者曾用过，跳入下一循环
            if (self.path and nums[i] < self.path[-1]) or nums[i] in usage_list:
                continue
            usage_list.add(nums[i])
            self.path.append(nums[i])
            self.backtracking(nums, i+1)
            self.path.pop() 
```

### LC40.组合总和II

给定一个数组 candidates 和一个目标数 target ，找出 candidates 中所有可以使数字和为 target 的组合。

candidates 中的每个数字在每个组合中只能使用一次。

说明： 所有数字（包括目标数）都是正整数。 解集不能包含重复的组合。

示例 1: 输入: candidates = [10,1,2,7,6,1,5], target = 8, 所求解集为: [ [1, 7], [1, 2, 5], [2, 6], [1, 1, 6] ]

把所有组合求出来，再用set或者map去重，这么做很容易超时！**所以要在搜索的过程中就去掉重复组合。**


```python
       def bt(index, cur_sum):
           if cur_sum > target:
                return
            
            if cur_sum == target:
                reses.append(res[:])
                return 
            
            if index >len(nums):
                return
            
            used = set()
            for i in range(index,len(nums)):
                if nums[i] in used:
                    continue
                used.add(nums[i])
                res.append(nums[i])
                bt(i+1, cur_sum+nums[i])
                res.pop() if cur_sum > target:
                return
            
            if cur_sum == target:
                reses.append(res[:])
                return 
            
            if index >len(nums):
                return
            
            used = set()
            for i in range(index,len(nums)):
                if nums[i] in used:
                    continue
                used.add(nums[i])
                res.append(nums[i])
                bt(i+1, cur_sum+nums[i])
                res.pop()
```