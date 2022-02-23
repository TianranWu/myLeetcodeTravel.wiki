## Problems that using Stack

### LC22.

### LC32.Longest Valid Parentheses
[[Leetcode](https://leetcode-cn.com/problems/longest-valid-parentheses/)]

## Non-decreasing stack

### LC. 739 每日温度

怎么能想到用单调栈呢？ 什么时候用单调栈呢？

通常是一维数组，要寻找任一个元素的右边或者左边第一个比自己大或者小的元素的位置，此时我们就要想到可以用单调栈了。

时间复杂度为$O(n)$。

例如本题其实就是找找到一个元素右边第一个比自己大的元素。

此时就应该想到用单调栈了。