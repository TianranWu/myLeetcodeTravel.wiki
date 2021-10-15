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

### LC516. Longest Palindromic Subsequence
    单个字符串的dp，顺序一定要记得i从最大len递降，j从i递增。

### LC664. Strange Printer
### LC1035. 不相交的线

    和1143相同，本质都是球最长公共子序列。

### LC1143. 最长公共子序列

    以二维的dp矩阵居多，通常以i和j来表示。
    一定要分析清楚依赖关系，从而确定ij在循环中应该是递增还是递减。