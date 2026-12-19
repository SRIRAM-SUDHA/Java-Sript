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

//  slow 1x 
//  fast 2x when it reaches the end the slow will be at middle
//  difference => 1x which is middle
var middleNode = function(head) {
    // let f = s = head => as the s will fall into to global variable 
    let f, s
    f = s = head
    while (f && f.next){ // checking that for even and add that it null or it next value will null at the end
        s = s.next
        f = f.next.next
    }
    return s
};
};```