Looking across all the linked list problems we worked through (`isPalindrome`, `removeElements`, `removeNthFromEnd`, `deleteDuplicates`, `oddEvenList`, `addTwoNumbers`, `mergeTwoLists`, `rotateRight`, and `swapPairs`), your high-level algorithmic intuition is actually **very strong**. You consistently spot the right pattern (fast/slow pointers, reversing in-place, dummy nodes, two-pointer gaps).

Every single bug you hit came down to **5 recurring mental habits** at the implementation level. Fixing how you visualize those 5 habits will eliminate ~90% of your linked list bugs.

---

### 1. The 5 Recurring Patterns in Your Mistakes

#### Pattern A: Confusing "Landing ON a node" vs. "Landing BEFORE a node"

* **Where it happened:** `removeNthFromEnd` (two different versions), `rotateRight`, `swapPairs`.
* **What happened:** You counted steps to reach the target node itself, forgetting that in a singly-linked list, **you cannot delete, insert before, or swap a node unless your pointer is sitting one step BEFORE it** (because there are no `.prev` pointers).
* **The Fix:** Whenever you need to modify node $X$, your pointer's target is **$X - 1$**.
* Delete $N$-th from end $\rightarrow$ stop at $(N + 1)$-th from end.
* Rotate right by $k$ $\rightarrow$ stop at the **new tail** (one node *before* the new head).
* Swap a pair `(s, f)` $\rightarrow$ keep a `prev` pointer right *before* `s`.



#### Pattern B: `while (curr)` vs. `while (curr.next)` — Stopping One Step Too Late (or Early)

* **Where it happened:** `removeNthFromEnd` (`while (s)` ran 1 extra step onto `null`), `swapPairs` (`while (s && f && s.next && f.next)` stopped 1 pair too early), `deleteDuplicates` (`f.next.val` crashed on the tail).
* **What happened:** Checking `while (curr)` lets `curr` step onto `null` on the final iteration. Checking `while (curr.next)` stops `curr` *on* the last node.
* **The Fix:** Ask one question before writing `while (...)`: **"What is the furthest node my pointer is allowed to stand on inside the loop?"**
* If you need `curr` to reach `null` (like reversing a whole list or summing digits): `while (curr)`
* If you need `curr` to stop on the **tail node** (so `curr.next` is still valid): `while (curr.next)`
* If your loop body reads `curr.next.next` or `curr.next.val`: your `while` condition **must** guard `curr && curr.next`.



#### Pattern C: Losing the Anchor & Forgetting to Stitch

* **Where it happened:** `removeElements` (`return pointer.next` after `pointer` walked to the end), `addTwoNumbers` (`dummy = node` overwrote the head), `swapPairs` (swapped `3 -> 4` to `4 -> 3`, but `1.next` still pointed to `3`).
* **What happened:** In linked lists, pointers are just arrows. When you move a pointer (`curr = curr.next`) or rewire a group (`4 -> 3`), nothing automatically stays behind to remember the start or connect the previous group.
* **The Fix:** Always separate your pointers into two strict roles:
1. **Anchor pointers** (`dummy`, `head`, `s` in `oddEvenList`) — **never move** after initialization.
2. **Runner pointers** (`curr`, `f`, `slow`) — do the walking and rewiring.



#### Pattern D: Rewiring Arrows Before Saving the Next Step

* **Where it happened:** `deleteDuplicates` (`s.next = f.next.next` skipped a valid node), `removeElements` (`a.next = a.next` forgot to advance `a`), `isPalindrome` (`prev.val !== prev.next` compared a number to a node object).
* **What happened:** Modifying `.next` changes what `curr.next` means on the very next line.
* **The Fix:** Treat every pointer update like a physical cut-and-paste:
* **Rule:** Never break a `.next` link until another variable is holding onto the node you still need to visit (`const next = curr.next`).
* **Type check in your head:** `.val` is a **number**, `.next` is a **Node (or `null`)**. Never compare or assign a `.val` to a `.next`.



#### Pattern E: JavaScript-Specific Traps

* **`<=` with `undefined` (`mergeTwoLists`):** `5 <= undefined` is `false`, which silently routed execution into the `else` branch.
* **Bitwise `&` vs. Logical `&&` (`removeElements`):** `pointer & pointer.next` evaluates to `0` on objects.
* **Chained assignment (`let f = s = dummy`):** Without `let` before `s`, `s` becomes a global variable (crashes in strict mode). Always write `let f = dummy, s = dummy;`.
* **Optional chaining on `null` (`l1.val ?? 0`):** If `l1` itself is `null`, `l1.val` still crashes; it must be `l1?.val ?? 0`.

---

### 2. How to Visualize Linked Lists So You Don't Miss Corner Cases

Don't try to hold pointer movements in your head abstractly. Use this **3-step visual mental model** before writing a single line of code:

#### Step 1: Draw Boxes with Arrows on a 4-Node List (`1 -> 2 -> 3 -> 4 -> null`)

Never test your logic first on a 5-node or 6-node list, and never imagine an array. Draw:
`[dummy] -> [1] -> [2] -> [3] -> [4] -> null`
Put variable names **underneath** the boxes to represent pointers:

```text
[dummy] -> [1] -> [2] -> [3] -> [4] -> null
  ^         ^      ^
 prev       s      f

```

Every time you write `s = s.next`, mentally erase `^` under `[1]` and draw it under `[2]`. Every time you write `s.next = f.next`, erase the arrow coming out of `[1]` and redraw it to `[3]`. **If an arrow doesn't point to a box anymore, that box is lost forever.**

#### Step 2: Run the "4 Corner-Case Gauntlet" Before Submitting

Before hitting Submit on any linked list problem, trace your code against these exact 4 inputs (takes 30 seconds):

1. **Empty list (`null`):** Does line 1 access `head.next` or `head.val` without checking `if (!head)`?
2. **Single node (`[1] -> null`):** Does `head.next` being `null` cause `head.next.next` or `head.next.val` to crash?
3. **Target is at the `head`:** What if the node to delete, swap, or rotate is the very first node? *(If yes, did you use a `dummy` node?)*
4. **Target is at the `tail` (last node):** When your loop reaches `[4] -> null`, does your loop exit cleanly, or does it run one extra iteration on `null`?

#### Step 3: Use the "Fencepost Rule" for Loops & Counts

Whenever you write a `for` loop or a `count` to move a pointer $k$ steps:

* `for (let i = 0; i < k; i++)` moves the pointer **exactly $k$ arrows forward**.
* Ask yourself: *"If I start at `dummy` and follow $k$ arrows, which box am I standing on?"*
* Start at `dummy`, $k = 1$ arrow $\rightarrow$ standing on Node 1 (`head`).
* Start at `dummy`, $k = 2$ arrows $\rightarrow$ standing on Node 2.
* Start at `head`, $k = 2$ arrows $\rightarrow$ standing on Node 3.



---

### 3. Your Pre-Code Checklist (Keep This Next to You)

Whenever you solve a linked list problem, run through these 4 quick questions before coding:

1. **Could `head` change** (deletion, rotation, insertion, swapping, merging)? $\rightarrow$ **Start with `const dummy = new ListNode(0, head)` and end with `return dummy.next`.**
2. **Am I modifying a node?** $\rightarrow$ **Stop my pointer one node BEFORE it.**
3. **What is the deepest property I read inside `while`?**
* Reads `curr.val` $\rightarrow$ `while (curr)`
* Reads `curr.next.val` or `curr.next.next` $\rightarrow$ `while (curr && curr.next)`
* Reads `curr.next.next.next` $\rightarrow$ `while (curr && curr.next && curr.next.next)`


4. **Did I advance my runner pointer in *every* branch** (both `if` and `else`), so it can never get stuck in an infinite loop?

Your pattern recognition is already there—now it's just about slowing down for 15 seconds on the pointer boundaries (`curr` vs. `curr.next`, and landing *before* vs. *on* the target). 