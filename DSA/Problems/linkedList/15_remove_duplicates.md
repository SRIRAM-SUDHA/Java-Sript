```javascript
    var deleteDuplicates = function(head) {
        let point = head
        while(point && point.next){
            if (point.val === point.next.val){
                point.next = point.next.next
            }else{
                point = point.next
            }
        }
        return head
    };
```




There are four issues in your `deleteDuplicates` implementation (assuming LeetCode 83: Remove Duplicates from Sorted List, keeping one copy of each value):

### 1. Null-pointer crashes (`f.next.val` and `f.next.next`)

* When `f` reaches the last node, `f.next` is `null`. Evaluating `f.next.val` throws `TypeError: Cannot read properties of null (reading 'val')`.
* Both the outer `while` condition and the inner duplicate check must verify that `f.next` is not `null`.

### 2. Skipping one node too many (`s.next = f.next.next`)

* Inside `while (f && f.next && f.val === f.next.val)`, `f` advances until `f` is sitting on the **last** duplicate node.
* Therefore, `f.next` is the **next distinct node**. Setting `s.next = f.next.next` skips over that distinct node! It should be `s.next = f.next`.

### 3. Infinite loop when duplicates reach the end of the list

* Suppose the list ends with duplicates: `1 -> 2 -> 2`.
* `f` advances to the last `2`, `s.next` is set to `null`, and the loop repeats—with `f` still pointing to the last `2`! Because `f` isn't advanced after `s.next = f.next`, the outer `while` loop never terminates.

### 4. Unnecessary second pointer (`s`)

* Because the list is sorted and you always keep the first occurrence of each value, you only need a single pointer (`curr`).

---

### Clean Single-Pointer Solution

```javascript
var deleteDuplicates = function(head) {
    let curr = head;

    while (curr && curr.next) {
        if (curr.val === curr.next.val) {
            // Bypass the duplicate node; stay on curr to check the new curr.next
            curr.next = curr.next.next;
        } else {
            // Next value is distinct, safe to move forward
            curr = curr.next;
        }
    }

    return head;
};

```

### How Your Two-Pointer Version Would Look Fixed

If you prefer the "jump over the entire duplicate block at once" style using `s` and `f`:

```javascript
var deleteDuplicates = function(head) {
    let s = head, f = head;

    while (f && f.next) {
        if (f.val !== f.next.val) {
            s = f = f.next;
        } else {
            while (f.next && f.val === f.next.val) {
                f = f.next;
            }
            s.next = f.next;
            s = f = f.next;
        }
    }

    return head;
};

```

Both approaches run in **$O(n)$ time** and **$O(1)$ space**, though the single-pointer version avoids nested loops and extra pointer updates.