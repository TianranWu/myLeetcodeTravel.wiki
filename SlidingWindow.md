### LC.3 Longest Substring Without Repeating Characters [[Leetcode]](https://leetcode-cn.com/problems/longest-substring-without-repeating-characters/) [[My solution]](https://github.com/TianranWu/myLeetcodeTravel/blob/main/%5BToo%20slow%5D%20LC-3.%20Longest%20Substring%20Without%20Repeating%20Characters.ipynb)

Findings first: if you increase the start position, then the end position of the output will also increase!
So, there is always a sliding window from the start position to the end position.

Let us use two pointers to represent the window. one is the left margin and the other the right margin (start and the end respectively).

In each step, we need to continuously make the front pointer go down the string, and make the back pointer also go down and make sure there is no repeating inside the substring. When this step is finished, we check the current window size and compare it to the existed maximum size. Update the maximum if the current size is bigger.

Also, we need a hash structure (for example `set()` in `Python`) to ensure the non-repeating property. When the front pointer goes down, we remove one char from the hash. When the back pointer goes down, we add one char into it.

#### Complexity:

As both the front pointer and the back pointer go through the whole string, the time complexity would be: $ O(N) $ with $N$ the length of the string. 

