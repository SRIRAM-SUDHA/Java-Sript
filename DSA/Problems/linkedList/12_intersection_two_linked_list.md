```javascript
    /**
    * Definition for singly-linked list.
    * function ListNode(val) {
    *     this.val = val;
    *     this.next = null;
    * }
    */

    /**
    * @param {ListNode} headA
    * @param {ListNode} headB
    * @return {ListNode}
    */
    var getIntersectionNode = function(headA, headB) {
        // Approch 1 space- o(n) time - o(n+m)
        // const hash = new Set()
        // while(headA){
        //     hash.add(headA)
        //     headA = headA.next
        // }
        // while(headB){
        //     if(hash.has(headB)){
        //         return headB
        //     }
        //     headB = headB.next
        // }
        // return null

    // Approch 2 space- o(1) time - o(n+m)
        let a = headA
        let b = headB

        while (a !== b){
            a = a === null ? headB : a.next
            b = b === null ? headA : b.next
        }

        return b
    };
```

This algorithm finds the intersection node of two singly-linked lists in **$O(m + n)$ time** and **$O(1)$ space** using a clever two-pointer trick that eliminates the need to measure list lengths first.

### Core Idea: Equalizing the Distance

If two lists have different lengths before their intersection, two pointers starting at `headA` and `headB` won't reach the intersection at the same time.

By redirecting each pointer to the head of the **other** list when it hits `null`, both pointers end up traveling the exact same total distance: **`length(A) + length(B)`**.

* **Pointer `a` travels:** `List A` $\rightarrow$ `List B`
* **Pointer `b` travels:** `List B` $\rightarrow$ `List A`

Because $A + B = B + A$, any length difference before the intersection cancels out on the second pass, guaranteeing they collide at the exact intersection node.

---

### Walkthrough: When Lists Intersect

Suppose:

* **List A:** `4 -> 1 -> 8 -> 4 -> 5` (unique part: 2 nodes, shared part: 3 nodes)
* **List B:** `5 -> 6 -> 1 -> 8 -> 4 -> 5` (unique part: 3 nodes, shared part: 3 nodes)
* **Intersection:** Node `8`

| Step | Pointer `a` | Pointer `b` | Notes |
| --- | --- | --- | --- |
| **Start** | `4` (headA) | `5` (headB) |  |
| **1** | `1` | `6` |  |
| **2** | `8` | `1` |  |
| **3** | `4` | `8` |  |
| **4** | `5` | `4` |  |
| **5** | `null` | `5` | `a` reaches end of List A |
| **6** | `5` (**headB**) | `null` | `a` jumps to `headB`; `b` reaches end of List B |
| **7** | `6` | `4` (**headA**) | `b` jumps to `headA` |
| **8** | `1` | `1` | Both are now 1 step away from intersection |
| **9** | **`8`** | **`8`** | **`a === b`! Loop terminates and returns Node `8`.** |

---

### What if They Do NOT Intersect?

If the lists never meet, the loop still terminates cleanly instead of running forever:

* **List A** (length 2): `1 -> 2 -> null`
* **List B** (length 3): `3 -> 4 -> 5 -> null`

After $2 + 3 = 5$ steps, both `a` and `b` reach the end of their second list at the exact same moment, meaning **`a === null` and `b === null**`. Since `null === null` is `true`, the `while (a !== b)` loop exits and returns `null`.

### Key Subtlety to Remember

* **Reference comparison (`a !== b`), not value comparison (`a.val !== b.val`):** Two nodes can have the same value (like node `1` in the example above) without being the same node in memory. Comparing `a !== b` checks whether both pointers reference the exact same object.
* **Advancing to `null` before switching:** Notice that `a` steps onto `null` for one iteration (`a === null ? headB : a.next`) rather than jumping directly from the tail node to `headB`. That extra `null` step ensures both pointers take the exact same number of steps when there is no intersection.