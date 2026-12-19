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
 * @return {ListNode}
 */

// pre = null
//     II-> II
//     curr  temp
//  intialize with null then store the next of the cuurent and detach and attach current to previous and move prev to curr and curr to next which is temp
var reverseList = function(head) {
    let prev = null
    let curr = head

    while (curr){
        let temp = curr.next
        curr.next = prev
        prev = curr
        curr = temp
    }
    return prev
};
```