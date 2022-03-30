### LC33. Search in rotated array

### LC34. Find First and Last Position of Element in Sorted Array

同一个二分函数可以找出第一个大于等于x的值，也可以找出第一个大于x的值

``` python
 while left < right:
                # print(left,right, mid)
    mid = (left + right) // 2
                # print(left,right, mid)
    if list1[mid] > target or (lower and list1[mid] >= target):
         right = mid
         ans = mid
      else:

         left = mid+1
return ans
```

### Fina the duplicate number 

[Leetcode](https://leetcode.com/problems/find-the-duplicate-number/)