2. Add Two Numbers

```
re = ListNode(val=0,next=None)
r = re
```

keep updating `r`, but at last we return `re.next`.

That means, `r` always points at the last node, while `re` points at the very beginning.