```javascript
    /**
     * Definition for singly-linked list.
     * function ListNode(val) {
     *     this.val = val;
     *     this.next = null;
     * }
     */

    /**
     * @param {ListNode} head
     * @return {boolean}
     */
    var hasCycle = function(head) {
        let set = new Set() // 
        let curr = head
        while (curr){
            if (set.has(curr)){
                return true
            }
            set.add(curr)
            curr = curr.next
        }
        return false
    };

    To find the exact starting node of a cycle (**LeetCode 142: Linked List Cycle II**) in **$O(1)$ space**, use a two-phase version of Floyd’s algorithm:

1. **Detect the meeting point:** Move `slow` by 1 step and `fast` by 2 steps until `slow === fast`. (If `fast` reaches `null`, there is no cycle—return `null`.)
2. **Find the cycle entrance:** Reset `slow` back to `head`, keep `fast` at the meeting point, and advance **both by 1 step at a time**. The node where they collide again is the exact start of the cycle.

```javascript
var detectCycle = function(head) {
    let slow = head, fast = head;

    // Phase 1: Find the meeting point inside the cycle
    while (fast && fast.next) {
        slow = slow.next;
        fast = fast.next.next;

        if (slow === fast) {
            // Phase 2: Move slow to head and advance both 1 step at a time
            slow = head;
            while (slow !== fast) {
                slow = slow.next;
                fast = fast.next;
            }
            return slow;
        }
    }

    return null;
};
```

---

### Why Phase 2 Lands on the Cycle Start

Define three distances along the list:

* **$L$** = distance from `head` to the **cycle start**
* **$d$** = distance from the **cycle start** to the **first meeting point**
* **$C$** = total length of the **cycle**

When `slow` and `fast` first meet:

* Distance traveled by `slow`: $L + d$
* Distance traveled by `fast`: $L + d + kC$ (where $k \ge 1$ is the number of extra laps `fast` completed)

Because `fast` moves at twice the speed of `slow`:

$$2(L + d) = L + d + kC$$

Subtracting $(L + d)$ from both sides gives:

$$L + d = kC \implies L = kC - d = (k - 1)C + (C - d)$$

* **$L$** is the distance from `head` to the cycle start.
* **$C - d$** is the remaining distance from the meeting point forward to the cycle start.

Because those two distances are equal (modulo full laps $C$), starting one pointer at `head` and the other at the meeting point—both moving 1 step per iteration—makes them arrive at the cycle entrance on the exact same step.

---

### Complexity

* **Time Complexity:** **$O(n)$** — Phase 1 takes at most $n$ steps, and Phase 2 takes $L < n$ steps.
* **Space Complexity:** **$O(1)$** — Only two pointers are used.
```