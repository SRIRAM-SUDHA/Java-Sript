```javascript
var oddEvenList = function(head) {
    if(!head) return null
    let f1 = head, f2 = s = head.next
    while(f1.next && f2.next){
        f1.next = f1.next.next
        f2.next = f2.next.next
        f1 = f1.next
        f2 = f2.next
    }
    f1.next = s
    return head
};
```