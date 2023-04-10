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

### LC143. Reorder List

链表综合题，要复习。

解法：

- 快慢指针分两半，cut一下前半！

- reverse后半

- Merge一下

You are given the head of a singly linked-list. The list can be represented as:

`L0 → L1 → … → Ln - 1 → Ln`
Reorder the list to be on the following form:

`L0 → Ln → L1 → Ln - 1 → L2 → Ln - 2 → …`
You may not modify the values in the list's nodes. Only nodes themselves may be changed.


```python
class Solution:
    def reorderList(self, head: Optional[ListNode]) -> None:
        """
        Do not return anything, modify head in-place instead.
        """

        fast = head
        slow = head
        while fast and fast.next:
            fast = fast.next.next
            slow = slow.next
        
        # even nodes: part 1 num = part 2 num + 2
        # odd nodes: part 1 num = part 2 num + 1

        # reverse second part
        p2 = slow.next
        slow.next = None # cut!!!
        pre = None
        while p2:
            nxt = p2.next
            p2.next = pre
            pre = p2
            p2 = nxt

        p1,p2 = head, pre
        while p1 and p2:
            nxt1 = p1.next
            nxt2 = p2.next

            p1.next = p2
            p2.next = nxt1

            p1 = nxt1
            p2 = nxt2
```


