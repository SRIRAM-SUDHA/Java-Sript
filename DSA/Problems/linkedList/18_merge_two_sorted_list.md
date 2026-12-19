```javascript
var mergeTwoLists = function(list1, list2) {
    let dummy = new ListNode()
    let temp = dummy
    while(list1 || list2){
        if (list1?.val <= list2?.val){
            dummy.next = list1
            list1 = list1 ? list1.next : list1
        }else{
            dummy.next = list2
            list2 = list2 ? list2.next : list2
        }
        dummy = dummy.next
    }
    return temp.next
};```

The mistake is in your comparison `if (list1?.val <= list2?.val)` when **one of the lists reaches `null**`.

### What happens in JavaScript when one list ends

Suppose `list1` has nodes left (`list1.val = 5`), and `list2` is `null`:

1. `list1?.val` evaluates to `5`.
2. `list2?.val` evaluates to **`undefined`**.
3. JavaScript evaluates `5 <= undefined` as **`false`** (because `undefined` coerces to `NaN`, and any comparison with `NaN` returns `false`).
4. Because the `if` condition is `false`, execution enters the **`else`** branch!
5. Inside `else`, `dummy.next = list2` sets `dummy.next = null`, and `dummy = dummy.next` sets **`dummy = null`**.
6. On the very next iteration of `while (list1 || list2)`, `dummy` is `null`, so `dummy.next = list1` crashes with `TypeError: Cannot set properties of null (setting 'next')`.

---

### How to Fix It (Standard `while (list1 && list2)` Pattern)

Loop only while **both** lists still have nodes (`list1 && list2`), so neither `val` is ever `undefined`. Once one list runs out, attach the entire remainder of the non-empty list in a single step ($O(1)$) instead of walking through it node by node:

```javascript
var mergeTwoLists = function(list1, list2) {
    const dummy = new ListNode(0);
    let curr = dummy;

    while (list1 && list2) {
        if (list1.val <= list2.val) {
            curr.next = list1;
            list1 = list1.next;
        } else {
            curr.next = list2;
            list2 = list2.next;
        }
        curr = curr.next;
    }

    // Attach whichever list still has remaining nodes
    curr.next = list1 || list2;

    return dummy.next;
};

```

### Alternative (Keeping Your `while (list1 || list2)` Structure)

If you want to keep a single `while (list1 || list2)` loop, default `undefined` values to `Infinity` so a finished list always loses the comparison:

```javascript
if ((list1?.val ?? Infinity) <= (list2?.val ?? Infinity))

```

*(Note: The `while (list1 && list2)` version above is faster in practice because `curr.next = list1 || list2` links the remaining tail in $O(1)$ time without iterating over the leftover nodes.)*