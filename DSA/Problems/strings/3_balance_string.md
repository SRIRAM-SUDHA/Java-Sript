```js
/**
 * @param {string} s
 * @return {number}
 */
var balancedStringSplit = function(s) {
    let rCount = 0
    let lCount = 0
    let subCount = 0

    for (let i = 0; i < s.length; i++){
        if (s[i] === "L"){
            lCount++
        }else{
            rCount++
        }

        if (rCount === lCount){
            subCount++
            rCount = lCount = 0
        }
    }
    return subCount
    
};
```

<b>using the temp variable is clean`</b> 

```js
/**
 * @param {string} s
 * @return {number}
 */
var balancedStringSplit = function(s) {
    let temp = 0
    let subCount = 0

    for (let i = 0; i < s.length; i++){
        if (s[i] === "L"){
            temp++
        }else{
            temp--
        }

        if (rCount === lCount){
            subCount++
        }
    }
    return subCount
    
};
```