```javascript
    /**
     * Definition for singly-linked list.
     * function ListNode(val, next) {
     *     this.val = (val===undefined ? 0 : val)
     *     this.next = (next===undefined ? null : next)
     * }
     */
    /**
     * @param {ListNode} head
     * @param {number} val
     * @return {ListNode}
     */
    var removeElements = function(head, val) {
        let dummy = new ListNode(null, head)
        let pointer = dummy
        while(pointer && pointer.next){
            if (pointer.next.val === val){
                pointer.next = pointer.next.next
            }else{
                pointer = pointer.next
            }
        }
        return dummy.next
    };
```

You are hitting **Time Limit Exceeded (TLE)** because your pointer `a` never moves forward in the `else` block—creating an infinite loop.

### What went wrong in your code

1. **Infinite loop (`a.next = a.next`):** When `a.next.val !== val`, you assign `a.next` to itself instead of advancing `a` (`a = a.next`). As soon as the loop hits any node that doesn't match `val`, `a` stays stuck on that same node forever.
2. **Crash on empty list (`while (a.next)`):** If `head` is `null` (`[]`), `a` is `null`, so accessing `a.next` throws a `TypeError: Cannot read properties of null`.
3. **Head node is never checked:** Because you start checking at `a.next`, if the very first node (`head.val === val`) needs to be removed (e.g., `[7, 7, 7, 7]`, `val = 7`), it gets skipped and remains in the returned list.

---

### Corrected Code (Using a Dummy Node)

Using a dummy node before `head` lets you handle removing the head node with the exact same logic as every other node:

```javascript
var removeElements = function(head, val) {
    const dummy = new ListNode(0, head);
    let curr = dummy;

    while (curr.next !== null) {
        if (curr.next.val === val) {
            // Skip the matching node (do not advance curr yet, 
            // because the new curr.next might also equal val)
            curr.next = curr.next.next;
        } else {
            // Safe to move forward
            curr = curr.next;
        }
    }

    return dummy.next;
};

```

### Why `curr` only advances in the `else` branch

* **When a match is found (`curr.next.val === val`):** You bypass `curr.next` (`curr.next = curr.next.next`), bringing a brand-new node into the `curr.next` spot. Staying on `curr` ensures that new node gets checked on the next iteration (essential for consecutive matches like `[1, 6, 6, 2]`).
* **When no match is found (`else`):** `curr.next` is confirmed safe to keep, so you move forward with `curr = curr.next`.