### LC12,13 Integar and Roman

- Note: The trick is that the last letter is always added. Except the last one, if one letter is less than its latter one, this letter is subtracted.
```python
# @param {string} s
# @return {integer}
def romanToInt(self, s):
    roman = {'M': 1000,'D': 500 ,'C': 100,'L': 50,'X': 10,'V': 5,'I': 1}
    z = 0
    for i in range(0, len(s) - 1):
        if roman[s[i]] < roman[s[i+1]]:
            z -= roman[s[i]]
        else:
            z += roman[s[i]]
    return z + roman[s[-1]]

```

```python

def intToRoman(self, num: int) -> str:
    d = {1000: 'M', 900: 'CM', 500: 'D', 400: 'CD', 100: 'C', 90: 'XC', 50: 'L', 40: 'XL', 10: 'X', 9: 'IX', 5: 'V', 4: 'IV', 1: 'I'} 
        
    res = ""
        
    for i in d:
        res += (num//i) * d[i]
        num %= i
        
    return res
```
### LC14. Llongest common prefix

Use python property: strings can be compared using ASCII. Just compare `max(string)` with `min(string)`.

### LC709. To lower case
[[Leetcode](https://leetcode.com/problems/to-lower-case/)]

`ord()`: from a char to its ASCII code.

ASCII: 65-90 is the border case, with +32, is the lower case.


### 819 Most common words
[[Leetcode](https://leetcode.com/problems/most-common-word/)]

`s.isalnum()`

### LC1190. Reverse substrings between every pair of parentheses
[[Leetcode](https://leetcode.com/problems/reverse-substrings-between-each-pair-of-parentheses/)]
