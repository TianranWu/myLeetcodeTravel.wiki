链表的常用技巧：

1. 快慢指针：找环，找中点
2. 反转链表
3. Merge two together



### 2. Add Two Numbers

```python
re = ListNode(val=0,next=None)
r = re
```

keep updating `r`, but at last we return `re.next`.

That means, `r` always points at the last node, while `re` points at the very beginning.


### 19. Remove Nth Node From End of List

主要要防止有length == n 的情况。最好是可以加一个dummy。

### 21. Merge Two Sorted Lists
Create a dummy node and keep adding the new node to the tail.
```python
        while list1!=None or list2!=None:
             if list1==None or list1.val > list2.val:
                 head1.next = list2
                 head1 = head1.next
                 list2 = list2.next
             else:
                 head1.next = list1
                 head1 = head1.next
                 list1 = list1.next
```

归并法：
```python
if list1.val > list2.val:
    list2.next = self.mergeTwoLists(list1, list2.next)
    return list2
else:
    list1.next = self.mergeTwoLists(list1.next, list2)
    return list1
```

