```js
var isAnagram = function(s, t) {
 let res = 0
 for (let w of (s+t)){
 res ^= w
 }

 if (res) return false
 return true
};
```
```md
This XOR approach has two bugs that cause it to return true for strings that are not anagrams:

1. Bitwise ^ Turns Letters into 0

In JavaScript, for (let w of (s + t)) gives w as a single-character string like "a". The bitwise XOR operator (^) converts its operands to 32-bit integers:
• Non-numeric strings like "a" convert to NaN, which bitwise operators treat as 0.
• res ^= "a" becomes 0 ^ 0, so res stays 0 for any alphabetic input and always returns true.

2. XOR Cannot Detect Anagrams (Even with Character Codes)

Even if you fixed the type issue with w.charCodeAt(0), XOR only checks whether every character appears an even number of times in total—not whether s and t have the same characters.
• Counterexample: s = "aa", t = "bb"
• 97 ^ 97 ^ 98 ^ 98 evaluates to 0, falsely claiming "aa" and "bb" are anagrams.

The Optimal Fix: Character Frequency Counter

To verify an anagram in \(O(n)\) time and \(O(1)\) space (assuming lowercase English letters, as in LeetCode 242), count the frequency of each character:
javascript
var isAnagram = function(s, t) {
    if (s.length !== t.length) return false;

    const count = new Array(26).fill(0);

    for (let i = 0; i < s.length; i++) {
        count[s.charCodeAt(i) - 97]++;
        count[t.charCodeAt(i) - 97]--;
    }

    return count.every(c => c === 0);
};
Use code with caution.

Why This Works

• Early exit: If s and t have different lengths, they cannot be anagrams.
• Balanced counts: Incrementing for s and decrementing for t guarantees every bucket ends at 0 if and only if both strings contain the exact same characters in the exact same quantities.
Would you like to see how to adapt this if the input includes Unicode characters or spaces (using a Map), or compare its performance against the sorting approach?


```js
var isAnagram = function(s, t) {
    if (s.length !== t.length) return false
    let hash = {}
    for (let i = 0; i < s.length; i++ ){
        hash[s[i]] = (hash[s[i]] || 0) + 1
    }

    for (let x = 0; x < t.length; x++){
        if (!hash[t[x]]) return false
        hash[t[x]]--
    }

    return true
};
```