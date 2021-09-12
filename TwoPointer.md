### LC15. 3Sum 
[[My solution]](https://github.com/TianranWu/myLeetcodeTravel/blob/main/LC15.3sum.py)

Given an integer array nums, return all the triplets `[nums[i], nums[j], nums[k]]` such that `i != j, i != k`, and `j != k`, and `nums[i] + nums[j] + nums[k] == 0`. Notice that the solution set must not contain duplicate triplets.

Hint: assume `nums[i]<= nums[j]<= nums[k]`, then `nums[i]` is below 0.
with i go through every nums, define two pointers: left and right. left is from i+1, right is from the end.

-  if L!=i+1, and `nums[L] == nums[L-1]`, overlapping, L+=1
-  if `nums[i] + nums[L] + nums[R] == 0`, append it into the results. L+=1 and R-=1
-  if `nums[i] + nums[L] + nums[R] < 0`, L+=1 
-  if `nums[i] + nums[L] + nums[R] < 0`, R-=1 
