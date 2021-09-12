### LC13,14 Integar and Roman

```python
class Solution:
    def intToRoman(self, num: int) -> str:
        d = {1000: 'M', 900: 'CM', 500: 'D', 400: 'CD', 100: 'C', 90: 'XC', 50: 'L', 40: 'XL', 10: 'X', 9: 'IX', 5: 'V', 4: 'IV', 1: 'I'} 
        
        res = ""
        
        for i in d:
            res += (num//i) * d[i]
            num %= i
        
        return res
```


### LC709. To lower case
[[Leetcode](https://leetcode.com/problems/to-lower-case/)]

`ord()`: from a char to its ASCII code.

ASCII: 65-90 is the border case, with +32, is the lower case.


### 819 Most common words
[[Leetcode](https://leetcode.com/problems/most-common-word/)]

`s.isalnum()`

### LC1190. Reverse substrings between every pair of parentheses
[[Leetcode](https://leetcode.com/problems/reverse-substrings-between-each-pair-of-parentheses/)]
