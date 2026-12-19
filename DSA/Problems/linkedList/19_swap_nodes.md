```javascript
    var rotateRight = function(head, k) {
        if (!head) return head
        let length = 1
        let s = head
        while(s && s.next){
            length++
            s = s.next
        }
        // console.log(length)
        let gap = length%k
        let slow = head

        for (let i = 1 ; i < (length-gap - 1); i++){
            slow = slow.next
        }
        console.log(slow.val)
        let temp = slow.next
        s.next = head
        slow.next = null


        return temp
        
    };
```

Your code attempts to swap adjacent nodes in pairs by swapping `s` (first node of the pair) and `f` (second node of the pair). However, **it currently fails on lists of 2 or more nodes** due to two pointer bugs:

1. **The last pair is never swapped:** Your `while` condition checks `f.next`. On a 2-node list (`1 -> 2`), `f.next` is `null`, so the loop never runs at all and returns `1 -> 2` unchanged. On a 4-node list (`1 -> 2 -> 3 -> 4`), it swaps the first pair (`2 -> 1`) and stops before swapping `3 -> 4`.
2. **Broken link between swapped pairs:** Even when it swaps `1 -> 2` into `2 -> 1`, `1.next` points directly to `3` (`s.next = f.next`). When `3 -> 4` later swaps into `4 -> 3`, nothing updates `1.next` to point to `4`—so node `4` is lost (`2 -> 1 -> 3 -> null`).

---

### Step-by-Step Trace of Your Current Code on `1 -> 2 -> 3 -> 4`

* **Initial state:**
* `s = 1`, `f = 2`, `temp = 2` (saved as the new head)
* List: `1 -> 2 -> 3 -> 4`


* **Iteration 1** (`s=1, f=2, s.next=2, f.next=3` — all truthy):
1. `s.next = f.next` $\rightarrow$ `1.next = 3`
2. `f.next = s` $\rightarrow$ `2.next = 1` (First pair is now `2 -> 1 -> 3 -> 4`)
3. `s = s.next` $\rightarrow$ `s` moves to `3`
4. `f = s.next` $\rightarrow$ `f` moves to `4`


* **Iteration 2** (`s=3, f=4, s.next=4, f.next=null`):
* Because `f.next` is `null`, the `while` condition fails and the loop exits!
* `3` and `4` never swap.


* **Return `temp` (`2`):**
* Returns `2 -> 1 -> 3 -> 4` instead of `2 -> 1 -> 4 -> 3`.



---

### How to Fix It (Adding a `prev` Pointer)

To connect each swapped pair to the previous pair—and to swap the final pair when `f.next` is `null`—track the node right before the current pair using a `dummy` / `prev` pointer:

```javascript
var swapPairs = function(head) {
    if (!head || !head.next) return head;

    const dummy = new ListNode(0, head);
    let prev = dummy;
    let s = head;
    let f = head.next;

    while (s && f) {
        // 1. Swap the pair and connect prev to the new pair head (f)
        s.next = f.next;
        f.next = s;
        prev.next = f;

        // 2. Advance prev, s, and f to the next pair
        prev = s;
        s = s.next;
        f = s ? s.next : null;
    }

    return dummy.next;
};

```

### Trace of the Fixed Code on `1 -> 2 -> 3 -> 4`

1. **Start:** `dummy -> 1 -> 2 -> 3 -> 4` (`prev = dummy`, `s = 1`, `f = 2`).
2. **Iteration 1:**
* `1.next = 3`, `2.next = 1`, `dummy.next = 2` $\rightarrow$ `dummy -> 2 -> 1 -> 3 -> 4`.
* Advance: `prev = 1`, `s = 3`, `f = 4`.


3. **Iteration 2 (`s = 3, f = 4` — runs even though `f.next` is `null`):**
* `3.next = null`, `4.next = 3`, `1.next = 4` $\rightarrow$ `dummy -> 2 -> 1 -> 4 -> 3 -> null`.
* Advance: `prev = 3`, `s = null`, `f = null`.


4. **Loop ends** (`s` is `null`), returning `dummy.next` (`2 -> 1 -> 4 -> 3`).

* **Time Complexity:** $O(n)$
* **Space Complexity:** $O(1)$

Your code attempts to swap adjacent nodes in pairs by swapping `s` (first node of the pair) and `f` (second node of the pair). However, **it currently fails on lists of 2 or more nodes** due to two pointer bugs:

1. **The last pair is never swapped:** Your `while` condition checks `f.next`. On a 2-node list (`1 -> 2`), `f.next` is `null`, so the loop never runs at all and returns `1 -> 2` unchanged. On a 4-node list (`1 -> 2 -> 3 -> 4`), it swaps the first pair (`2 -> 1`) and stops before swapping `3 -> 4`.
2. **Broken link between swapped pairs:** Even when it swaps `1 -> 2` into `2 -> 1`, `1.next` points directly to `3` (`s.next = f.next`). When `3 -> 4` later swaps into `4 -> 3`, nothing updates `1.next` to point to `4`—so node `4` is lost (`2 -> 1 -> 3 -> null`).

---

### Step-by-Step Trace of Your Current Code on `1 -> 2 -> 3 -> 4`

* **Initial state:**
* `s = 1`, `f = 2`, `temp = 2` (saved as the new head)
* List: `1 -> 2 -> 3 -> 4`


* **Iteration 1** (`s=1, f=2, s.next=2, f.next=3` — all truthy):
1. `s.next = f.next` $\rightarrow$ `1.next = 3`
2. `f.next = s` $\rightarrow$ `2.next = 1` (First pair is now `2 -> 1 -> 3 -> 4`)
3. `s = s.next` $\rightarrow$ `s` moves to `3`
4. `f = s.next` $\rightarrow$ `f` moves to `4`


* **Iteration 2** (`s=3, f=4, s.next=4, f.next=null`):
* Because `f.next` is `null`, the `while` condition fails and the loop exits!
* `3` and `4` never swap.


* **Return `temp` (`2`):**
* Returns `2 -> 1 -> 3 -> 4` instead of `2 -> 1 -> 4 -> 3`.



---

### How to Fix It (Adding a `prev` Pointer)

To connect each swapped pair to the previous pair—and to swap the final pair when `f.next` is `null`—track the node right before the current pair using a `dummy` / `prev` pointer:

```javascript
var swapPairs = function(head) {
    if (!head || !head.next) return head;

    const dummy = new ListNode(0, head);
    let prev = dummy;
    let s = head;
    let f = head.next;

    while (s && f) {
        // 1. Swap the pair and connect prev to the new pair head (f)
        s.next = f.next;
        f.next = s;
        prev.next = f;

        // 2. Advance prev, s, and f to the next pair
        prev = s;
        s = s.next;
        f = s ? s.next : null;
    }

    return dummy.next;
};

```

### Trace of the Fixed Code on `1 -> 2 -> 3 -> 4`

1. **Start:** `dummy -> 1 -> 2 -> 3 -> 4` (`prev = dummy`, `s = 1`, `f = 2`).
2. **Iteration 1:**
* `1.next = 3`, `2.next = 1`, `dummy.next = 2` $\rightarrow$ `dummy -> 2 -> 1 -> 3 -> 4`.
* Advance: `prev = 1`, `s = 3`, `f = 4`.


3. **Iteration 2 (`s = 3, f = 4` — runs even though `f.next` is `null`):**
* `3.next = null`, `4.next = 3`, `1.next = 4` $\rightarrow$ `dummy -> 2 -> 1 -> 4 -> 3 -> null`.
* Advance: `prev = 3`, `s = null`, `f = null`.


4. **Loop ends** (`s` is `null`), returning `dummy.next` (`2 -> 1 -> 4 -> 3`).

* **Time Complexity:** $O(n)$
* **Space Complexity:** $O(1)$



recursion way
```javascript
var swapPairs = function(head) {
    if (!head || !head.next) return head
    let l = head,  r = head.next
    l.next = swapPairs(r.next)
    r.next = l
    return r
};
```

mycode
```javascript
var swapPairs = function(head) {
    if (!head && !head.next) return head
    let temp = head.next.next
    head.next.next = head
    head.next = temp
    swap(head.next)
};
```

You improved the structure significantly—saving `temp = head.next.next` *before* overwriting `head.next.next` fixes the overwrite bug from your previous attempt.

There are **5 remaining bugs** to fix so it runs cleanly:

### 1. `&&` instead of `||` in the base case (`if (!head && !head.next)`)

* If `head` is `null`, `!head` is `true`, and `!head.next` throws a `TypeError: Cannot read properties of null (reading 'next')`.
* If `head` has 1 node (`1 -> null`), `!head` is `false`, so the `if` skips and `head.next.next` crashes.
* **Fix:** Use OR (`||`): `if (!head || !head.next) return head;`

### 2. You lost the pointer to the second node (`newHead`)

* `head.next` is the second node of the pair (e.g., node `2` in `1 -> 2`).
* Once you execute `head.next = temp`, `head` now points to `3`, and **nothing in your function points to node `2` anymore**—so you have nothing to return!
* **Fix:** Save `const second = head.next;` at the start so you can `return second;` at the end.

### 3. `head.next` needs the *result* of the recursive call, not `temp`

* Setting `head.next = temp` connects node `1` directly to node `3` (unswapped), and calling `swap(head.next)` on the next line ignores whatever the recursive call returns.
* **Fix:** Assign the recursive result directly: `head.next = swapPairs(temp);`

### 4. Wrong function name (`swap` vs. `swapPairs`)

* The function is named `swapPairs`, so `swap(...)` throws `ReferenceError: swap is not defined`.

### 5. Missing `return` statement

* Without `return second;` at the bottom, every recursive call returns `undefined`.

---

### Corrected Code (Using Your `temp` Variable)

```javascript
var swapPairs = function(head) {
    // 1. Base case: stop if 0 or 1 node left (must use ||, not &&)
    if (!head || !head.next) return head;

    // 2. Save both the new head (second) and the start of the remaining list (temp)
    const second = head.next;
    const temp = head.next.next;

    // 3. Reverse the current pair and stitch head to the swapped remainder
    second.next = head;
    head.next = swapPairs(temp);

    // 4. Return the new head of this swapped pair
    return second;
};

```

### Quick Trace on `1 -> 2 -> 3 -> 4`

1. `second = 2`, `temp = 3`.
2. `2.next = 1`.
3. `1.next = swapPairs(3)` $\rightarrow$ returns `4 -> 3 -> null`, so `1.next = 4`.
4. Returns `second` (`2`), giving `2 -> 1 -> 4 -> 3 -> null`.