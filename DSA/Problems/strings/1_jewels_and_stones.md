```javascript
var numJewelsInStones = function(jewels, stones) {
    const jset = new Set(jewels); // o(1)
    let count = 0
    for (let x of stones){ // o(n)
        if (jset.has(x)) count++ // o(1)
    } // ==> o(n*1) => o(1)
    return count
};
```

With `new Set(jewels)` directly (removing `.split("")`), let $J$ be the length of `jewels` and $S$ be the length of `stones`.

### Time Complexity: $O(J + S)$

* `new Set(jewels)` iterates through `jewels` once in $O(J)$ average time (it still does the same work under the hood, just without creating an extra array first).
* The `for...of` loop iterates through `stones` in $O(S)$ time, with each `jset.has(x)` lookup taking $O(1)$ average time.

### Space Complexity: $O(J)$ — or $O(1)$ under the problem's constraints

* **General case:** $O(J)$, because `jset` stores up to all unique characters from `jewels`.
* **With LeetCode's constraint** (only English letters, uppercase and lowercase): $O(1)$, since `jset` can hold at most 52 unique characters (`a-z` and `A-Z`), regardless of how long `jewels` is. Removing `.split("")` is what makes this strictly $O(1)$ space possible—because there is no longer an $O(J)$ intermediate array.

space complexity is o(1) as total cap and small together 52 which is very less and o(52) is o(1)
`set + string = o(1)`