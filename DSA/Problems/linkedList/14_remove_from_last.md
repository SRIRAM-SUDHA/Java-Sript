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
    * @param {number} n
    * @return {ListNode}
    */
    var removeNthFromEnd = function(head, n) {
        let dummy = new ListNode(0, head)
        let count = 0, p = s = dummy;
        while(s){
            s = s.next
            count++
            if(count > n+1){
                p = p.next
            }
        }

        p.next = p.next.next
        return dummy.next
    };
```

One small off-by-one bug remains: `while (s)` runs **one iteration too many**, causing `p` to land **on** the target node instead of **before** it.

### Trace on `[1, 2, 3, 4, 5]`, `n = 2`

List with dummy: `dummy(0) -> 1 -> 2 -> 3 -> 4 -> 5 -> null` (6 nodes total).

1. `s` starts at `dummy` (`count = 0`).
2. `while (s)` executes **6 times** (including when `s` is `5` and steps to `null`), so `count` reaches **6**.
3. `count > 2` is true for `count = 3, 4, 5, 6` (**4 times**), moving `p` 4 steps: `dummy -> 1 -> 2 -> 3 -> 4`.
4. `p` lands on **`4`** (the node to delete) instead of **`3`**, so `p.next = p.next.next` deletes `5` instead of `4`!
5. Even worse: when `n = 1` on `[1]`, `p` lands on `1` (the tail), and `p.next.next` throws `Cannot read properties of null (reading 'next')`.

---

### Two Ways to Fix It

#### Option 1: Change `while (s)` to `while (s.next)` (Stops 1 step earlier)

```javascript
var removeNthFromEnd = function(head, n) {
    let dummy = new ListNode(0, head);
    let count = 0, p = s = dummy;

    while (s.next) {
        s = s.next;
        count++;
        if (count > n) {
            p = p.next;
        }
    }

    p.next = p.next.next;
    return dummy.next;
};

```

#### Option 2: Keep `while (s)` and change `count > n` to `count > n + 1`

```javascript
var removeNthFromEnd = function(head, n) {
    let dummy = new ListNode(0, head);
    let count = 0, p = s = dummy;

    while (s) {
        s = s.next;
        count++;
        if (count > n + 1) {
            p = p.next;
        }
    }

    p.next = p.next.next;
    return dummy.next;
};

```

*(Note: Also watch out for `let p = s = dummy;` in strict mode—because `s` isn't preceded by `let`, JavaScript creates `s` as an implicit global variable, which throws a `ReferenceError` in strict environments. Use `let p = dummy, s = dummy;` instead.)*

The gap setup (`for (let i = 0; i < n; i++)`) is right, which puts `f` exactly `n` steps ahead of `s`. However, `while (f)` still advances both pointers **one step too far** because it includes the final step onto `null`.

### Trace on `[1, 2, 3, 4, 5]`, `n = 2`

List: `dummy(0) -> 1 -> 2 -> 3 -> 4 -> 5 -> null`

1. After the `for` loop (`2` steps): `f` is at `2`, `s` is at `dummy`.
2. In `while (f)`:
* Iteration 1: `f = 3`, `s = 1`
* Iteration 2: `f = 4`, `s = 2`
* Iteration 3: `f = 5`, `s = 3`
* Iteration 4: `f = null`, `s = 4` (loop ends)


3. `s` lands on **`4`** (the target node itself) instead of **`3`** (the node before it), so `s.next = s.next.next` deletes `5` instead of `4`—and crashes when `n = 1` because `s` lands on `5` and `s.next.next` throws a `TypeError`.

---

### Two Ways to Fix It

#### Option 1: Stop `f` at the last node (`while (f.next)`)

When `f` stops on the tail node (`5`) instead of `null`, `s` stops one node earlier (`3`), right before the target:

```javascript
var removeNthFromEnd = function(head, n) {
    let dummy = new ListNode(0, head);
    let f = dummy, s = dummy;

    // Create a gap of n nodes between f and s
    for (let i = 0; i < n; i++) {
        f = f.next;
    }

    // Move both until f reaches the last node
    while (f.next) {
        f = f.next;
        s = s.next;
    }

    s.next = s.next.next;
    return dummy.next;
};

```

#### Option 2: Advance `f` `n + 1` steps first, then keep `while (f)`

Giving `f` a gap of `n + 1` steps ensures that when `f` hits `null`, `s` is `n + 1` nodes from `null`—which is right before the $n$-th node from the end:

```javascript
var removeNthFromEnd = function(head, n) {
    let dummy = new ListNode(0, head);
    let f = dummy, s = dummy;

    // Create a gap of n + 1 nodes
    for (let i = 0; i <= n; i++) {
        f = f.next;
    }

    while (f) {
        f = f.next;
        s = s.next;
    }

    s.next = s.next.next;
    return dummy.next;
};

```

Both run in **$O(L)$ time** and **$O(1)$ space**, and note the declaration `let f = dummy, s = dummy;` to avoid creating an implicit global `s` variable.