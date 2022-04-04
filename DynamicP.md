### LC55.Jump Game

维护一个`int far`作为此时能到达的最远距离，遍历数组。

- 如果`far < cur_index`说明根本跳不到当前index。直接return False。
- far更新。
- 如果`far>max_index`那么直接判定能跳到最后。直接return True。


## 01背包问题

### LC416 数组分割

给定一个只包含正整数的非空数组。是否可以将这个数组分割成两个子集，使得两个子集的元素和相等。

注意: 每个数组中的元素不会超过 100 数组的大小不会超过 200

示例 1: 输入: [1, 5, 11, 5] 输出: true 解释: 数组可以分割成 [1, 5, 5] 和 [11].

示例 2: 输入: [1, 2, 3, 5] 输出: false 解释: 数组不能分割成两个元素和相等的子集.

``` python
    def canPartition(self, nums: List[int]) -> bool:
        target = sum(nums)
        if target % 2 == 1: return False
        target = target // 2
        dp = [0] * (target+1)
        # j is the current bag weight
        # dp[j] is the current max value under the weight j
        for i in range(len(nums)):
            for j in range(target,nums[i]-1,-1):
                dp[j] = max(dp[j], dp[j - nums[i]] + nums[i])
            
        return dp[-1] == target
```

### LC1049. Last Stone Weight II

Actually, this problem just asks you to find two sets of the smallest difference.

```python
def lastStoneWeightII(self, stones: List[int]) -> int:
        sumweight = sum(stones)
        target = sumweight // 2
        dp = [0] * 15001
        for i in range(len(stones)):
            for j in range(target, stones[i] - 1, -1):
                dp[j] = max(dp[j], dp[j - stones[i]] + stones[i])
        return sumweight -  2 * dp[target]
```

### LC494. Target Sum

You are given an integer array `nums` and an integer `target`.

You want to build an expression out of nums by adding one of the symbols '+' and '-' before each integer in nums and then concatenate all the integers.

For example, if nums = [2, 1], you can add a '+' before 2 and a '-' before 1 and concatenate them to build the expression "+2-1".
Return the number of different expressions that you can build, which evaluates to target.

Actually, this problem ask you to find two set (concatenate them with '+' inside), `left` and `right`. We have:
- `Lsum` + `Rsum` = `TotalSum`
- `Lsum` - `Rsum` = `Target`

So basically it asks you: How many ways to fill a bag, whose weight is `Lsum`?
        
```python
def findTargetSumWays(self, nums, target):
        """
        :type nums: List[int]
        :type target: int
        :rtype: int
        """
        
        Nsum = sum(nums)
        if abs(target) > Nsum or (Nsum + target) % 2 == 1: return 0
        Lsum = (target + Nsum) // 2      
        
        # to fill a bag, weight is Lsum
        # How many ways?
        dp = [0] * (Lsum+1)
        dp[0] = 1 
        # why? There is only one way to fill a weight 0 bag: to fill it with 0 thing.
        
        for i in range(len(nums)):
            for j in range(Lsum, nums[i]-1, -1):
                dp[j] += dp[j - nums[i]] # why not max?
        
        return dp[-1]
```

这里为啥递推公式不是max呢，是因为，想“装满”一个容量为x的背包，这时候我们有重量为1,2,3的物品，那么只需要看看装满x-1,x-2,x-3的背包分别有多少种方法，加和就可以了！！！这里正是遍历所有物品的重量，相加。

## 完全背包

每个物品可以多次被放进背包。

只要把01背包内层对背包的循环改成正序即可。

### LC518.Coin Change 2

```python
def change(self, amount: int, coins: List[int]) -> int:
        dp = [0] * (amount+1)
        dp[0] = 1
        for i in range(len(coins)):
            for j in range(coins[i],amount+1):
                dp[j] += dp[j-coins[i]]
                
        return dp[-1]
```
这里的递推公式可以参考LC494的进行理解。也是加和。

### LC377.Combination Sum IV

Given an array of distinct integers nums and a target integer target, return the number of possible combinations that add up to target.

排列组合问题，和LC518不一样，它是有序的。比如`[1,1,2] = 4`,`[1,2,1] = 4`算两个例子。因此背包里的物品是可以重复放而且可以颠倒顺序的，所以结果要比518多。

```python
def combinationSum4(self, nums: List[int], target: int) -> int:
        n = len(nums)
        dp = [0] * (target +1)
        dp[0] = 1
        
        for j in range(target+1): # Bags out
            for i in range(n): # items in
                if j-nums[i]>=0:
                    dp[j] += dp[j-nums[i]]
                   
        return dp[-1]
```

如果求组合数就是外层for循环遍历物品，内层for遍历背包。

如果求排列数就是外层for遍历背包，内层for循环遍历物品。

如果把遍历nums（物品）放在外循环，遍历target的作为内循环的话，举一个例子：计算dp[4]的时候，结果集只有 {1,3} 这样的集合，不会有{3,1}这样的集合，因为nums遍历放在外层，3只能出现在1后面！

所以本题遍历顺序最终遍历顺序：target（背包）放在外循环，将nums（物品）放在内循环，内循环从前到后遍历。

### LC139. Word Break

Given a string `s` and a dictionary of strings `wordDict`, return true if s can be segmented into a space-separated sequence of one or more dictionary words.

Note that the same word in the dictionary may be reused multiple times in the segmentation.

Input: s = "catsandog", wordDict = ["cats","dog","sand","and","cat"]

Output: false

```python
def wordBreak(self, s: str, wordDict: List[str]) -> bool:
        bagSize = len(s)+1
        itemSize = len(wordDict)
        dp = [False] * bagSize
        dp[0] = True
        
        # Permutation instead of combination. knapsack in outer traversal。
		# Allowed overlapping items，tracersal of knapsack should start with small value。
        # break when we meet a True at once
        for j in range(1, bagSize):
            for i in range(itemSize):
                if j-len(wordDict[i])>=0 and dp[j-len(wordDict[i])] and wordDict[i]==s[j-len(wordDict[i]):j]:                    
                    dp[j] = True
                    break
        return dp[-1]
```

### 完全平方数（Perfect Squares）

给定正整数 n，找到若干个完全平方数（比如 1, 4, 9, 16, ...）使得它们的和等于 n。你需要让组成和的完全平方数的个数最少。

给你一个整数 n ，返回和为 n 的完全平方数的 最少数量 。

完全平方数 是一个整数，其值等于另一个整数的平方；换句话说，其值等于一个整数自乘的积。例如，1、4、9 和 16 都是完全平方数，而 3 和 11 不是。

示例 1： 输入：n = 12 输出：3 解释：12 = 4 + 4 + 4

递推：

dp[j] 可以由dp[j - i * i]推出， dp[j - i * i] + 1 便可以凑成dp[j]。

此时我们要选择最小的dp[j]，所以递推公式：dp[j] = min(dp[j - i * i] + 1, dp[j]);

完全背包：

- 如果求组合数就是外层for循环遍历物品，内层for遍历背包。

- 如果求排列数就是外层for遍历背包，内层for循环遍历物品。

- 求最小数！外层for遍历背包，内层for遍历物品，还是外层for遍历物品，内层for遍历背包，**都是可以的！**

## Stock Problems

### LC309. Best Time to Buy and Sell Stock with Cooldown
[[Leetcode](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/)]
- Tips: State machine



## Others


### LC5. Longest Palindromic Substring 

[[Leetcode]](https://leetcode-cn.com/problems/longest-palindromic-substring/solution/zui-chang-hui-wen-zi-chuan-by-leetcode-solution/)[[My solution]](https://github.com/TianranWu/myLeetcodeTravel/blob/main/%5BNeed%20to%20Review%5D%20LC5.%20Longest%20palindromic%20string.ipynb)

**Every char in the string can be the centre**, so we go through every char. Since the length of the palindromic can be odd or even, we need to discuss the two cases for each centre. 
    

### LC11
    动态规划以及优化速度的方法（把比较和计算复用起来，放到后面去，每次循环都省一次计算）

### LC32. Longest Valid Parentheses
[[Leetcode](https://leetcode-cn.com/problems/longest-valid-parentheses/)]

    dp[i] is the length of the LVP which **ends** with s[i].
### LC131. Palindrome Partitioning

Given a string s, partition s such that every substring of the partition is a palindrome. Return all possible palindrome partitioning of s.

### LC132. Palindrome Partitioning II

Input: s = "aab", Output: 1

Explanation: The palindrome partitioning ["aa","b"] could be produced using 1 cut.


### LC516. Longest Palindromic Subsequence
    单个字符串的dp，顺序一定要记得i从最大len递降，j从i递增。
```python
if s[i] == s[j]:
    dp[i][j] = dp[i+1][j-1] + 2
else:
    dp[i][j] = max(dp[i+1][j], dp[i][j-1])
```

### LC664. Strange Printer
### LC1035. 不相交的线

    和1143相同，本质都是球最长公共子序列。

### LC1143. 最长公共子序列

    以二维的dp矩阵居多，通常以i和j来表示。
    一定要分析清楚依赖关系，从而确定ij在循环中应该是递增还是递减。