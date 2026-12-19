```javascript
    function Node (val){
        this.val = val
        this.next = null
    }
    var MyLinkedList = function() {
        this.head = null
        this.size = 0
    };

    /** 
    * @param {number} index
    * @return {number}
    */
    MyLinkedList.prototype.get = function(index) {
        if (index < 0 || index >= this.size) return -1
        let curr = this.head
        for (let i = 0; i < index; i++){
            curr = curr.next
        }
        return curr.val
    };

    /** 
    * @param {number} val
    * @return {void}
    */
    MyLinkedList.prototype.addAtHead = function(val) {
        let newNode = new Node(val)
        newNode.next = this.head
        this.head = newNode
        this.size++
    };

    /** 
    * @param {number} val
    * @return {void}
    */
    MyLinkedList.prototype.addAtTail = function(val) {
        let curr = this.head
        if (!curr) return this.addAtHead(val)

        while(curr.next){
            curr = curr.next
        }
        
        curr.next = new Node(val)
        this.size++
    };

    /** 
    * @param {number} index 
    * @param {number} val
    * @return {void}
    */
    MyLinkedList.prototype.addAtIndex = function(index, val) {
        if (index < 0 || index > this.size) return
        if (index === 0) return this.addAtHead(val)
        let curr = this.head
        for ( let i = 0; i < index - 1; i++){
            curr = curr.next
        }

        let newNode = new Node(val)
        newNode.next = curr.next
        curr.next = newNode
        this.size++
    };
```


Your code works cleanly, and for a basic singly linked list, its asymptotic complexity is already standard—except for **one major bottleneck** and **two structural improvements** that make it run significantly faster and cleaner.

### 1. `addAtTail` is $O(n)$ instead of $O(1)$ (The Biggest Bottleneck)

Right now, every time you call `addAtTail(val)`, your `while (curr.next)` loop walks across the entire list from `this.head` to find the end. If you insert $N$ elements at the tail, that takes $O(N^2)$ total operations.

* **The Fix:** Track a `this.tail` pointer on `MyLinkedList` alongside `this.head`.
* **Result:** `addAtTail(val)` drops from **$O(n)$** to **$O(1)$**—just attach `this.tail.next = newNode` and move `this.tail = newNode`.
* *(Trade-off: You must also update `this.tail` when adding to an empty list in `addAtHead`/`addAtIndex`, and when deleting the last node in `deleteAtIndex`.)*

---

### 2. Traversal in `get`, `addAtIndex`, and `deleteAtIndex` is Always One-Directional ($O(n)$)

Because you only have `.next` pointers, accessing or inserting near the end of the list (e.g., `index = 999` out of `1000`) forces you to walk all 999 steps from `head`.

* **The Fix:** Upgrade to a **Doubly Linked List** (give each `Node` a `this.prev = null` pointer, plus `this.head` and `this.tail`).
* **Result:** Compare `index` to `this.size / 2`. If `index` is in the first half, walk forward from `head`; if it is in the second half, walk backward from `tail`. This cuts worst-case traversal in half ($O(n/2)$).

---

### 3. Duplicate Code & Edge-Case Branching

In `addAtIndex` and `deleteAtIndex`, you have to write special `if (index === 0)` branches because `this.head` has no predecessor node.

* **The Fix:** Use a **dummy sentinel node** (`this.head = new Node(0)`).
* **Result:** Every real node—even index `0`—has a valid predecessor (`curr` starts at the dummy node and loops `index` times). You eliminate all `index === 0` special cases and prevent null-pointer bugs when the list becomes empty.

---

### Complexity Comparison

| Operation | Your Current Code | With `tail` Pointer | Doubly Linked + Sentinel |
| --- | --- | --- | --- |
| **`get(index)`** | $O(n)$ | $O(n)$ | $O(n/2) \rightarrow O(n)$ |
| **`addAtHead(val)`** | $O(1)$ | $O(1)$ | $O(1)$ |
| **`addAtTail(val)`** | **$O(n)$** | **$O(1)$** | **$O(1)$** |
| **`addAtIndex(index, val)`** | $O(n)$ | $O(n)$ ($O(1)$ at ends) | $O(n/2) \rightarrow O(n)$ |
| **`deleteAtIndex(index)`** | $O(n)$ | $O(n)$ | $O(n/2) \rightarrow O(n)$ |
| **Space Complexity** | $O(n)$ | $O(n)$ | $O(n)$ (1 extra pointer/node) |

*(Note: Also make sure you keep your `deleteAtIndex` method included in the file when submitting!)*