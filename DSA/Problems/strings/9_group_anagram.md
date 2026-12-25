"eat"   →   "aet"
"tea"   →   "aet"
"tan"   →   "ant"
"ate"   →   "aet"
"nat"   →   "ant"
"bat"   →   "abt"

"aet": ["eat", "tea", "ate"] 
"ant": ["tan", "nat"]
"bat": ["abt"]

approch 1
```js
var groupAnagrams = function(strs) {
    const hash ={}
    for (let s of strs){
        sortS = s.split("").sort().join("")
        hash[sortS] = hash[sortS] ?? [] 
        hash[sortS].push(s)
    }
    return Object.values(hash)
};
```
same approch but reducing the timecomplexity from n* mlogm to n*m 
approch 2

Actually basic idea of solution 2 is the same as solution 1, but difference between solution 1 and solution 2 is that we don't have to sort each character.

First of all, we create array with 26 length. 26 is number of alphablets.

After that, we use ASCII values.

"eat"
e = 101 - 97 = 4

 a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z
[0,0,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]

a = 97 - 97 = 0
 a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z
[1,0,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]

t = 116 - 97 = 19
 a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z
[1,0,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,0,0,0,0,0] (= final)

--------------------------
"tea"
t = 116 - 97 = 19

 a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z
[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,0,0,0,0,0]

e = 101 - 97 = 4
 a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z
[0,0,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,0,0,0,0,0]

a = 97 - 97 = 0
 a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z
[1,0,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,0,0,0,0,0] (= final)
```js
/**
 * @param {string[]} strs
 * @return {string[][]}
 */
var groupAnagrams = function(strs) {
    const hash ={}
    for (let s of strs){
        let count = new Array(26).fill(0)
        
        for (let c of s) count[c.charCodeAt(0) - 97]++
        
        sortS = count.join("#")
        hash[sortS] = hash[sortS] ?? [] 
        hash[sortS].push(s)
    }
    return [...Object.values(hash)]
};
```