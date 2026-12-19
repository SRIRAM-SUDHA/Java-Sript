```js
/**
 * @param {string} s
 * @return {boolean}
 */
var isPalindrome = function(s) {
    let left = 0
    let right = s.length -1
    while (left < right){
        while (s[left].match(/[^A-Za-z0-9]/)){
            left++
        }
        while (s[right].match(/[^A-Za-z0-9]/)){
            right--
        }
        if (s[left]?.toLowerCase() !== s[right]?.toLowerCase()){
            return false
        }
        left++
        right--
    }

    return true
};
```
```js
var isPalindrome = function(s) {
    let s = s.toLowerCase()
    let left = 0
    let right = s.length -1
    while (left < right){
        if (s[left].match(/[^a-z0-9]/)){
            left++
        }
        else if (s[right].match(/[^a-z0-9]/)){
            right--
        }
        else if (s[left] !== s[right]){
            return false
        }else{
            left++
            right--
        }
    }

    return true
};
```



/**
- @param {string} s
- @return {number}
 */
var maxFreqSum = function(s) {
    let count = {}

    for (let x of s){
        if (!count[x]) {
            count[x] = 0
        }
        count[x]++
    }

    let maxVowels = 0
    for (let y of "aeiou"){
        if (count[y]){
            maxVowels = Math.max(count[y], maxVowels)
            delete count[y]
        }
    }

    let maxConst = 0
    for (let z of Object.keys(count)){
        maxConst = Math.max(count[z], maxConst)
    }


    return maxConst + maxVowels

};
space and time complexity for this and 
what are other best approches


Let $n$ be the length of the string `s`.

### Time Complexity: $O(n)$

* The first `for...of` loop iterates through all $n$ characters of `s` in $O(n)$ time.
* The vowel loop iterates through a fixed 5 characters (`"aeiou"`), which is $O(1)$.
* `Object.keys(count)` and the final loop iterate over the remaining unique characters. Since there are at most 21 consonants in the lowercase English alphabet, this is bounded by $O(1)$ (or $O(k)$ in the general case where $k$ is the character set size).

### Space Complexity: $O(1)$

* Under the standard problem constraint (only lowercase English letters `'a'`–`'z'`), the `count` object holds at most 26 keys, making it **$O(1)$** space.
* In a general case with an unbounded character set, it would be $O(k)$, where $k$ is the number of unique characters in `s`.

---

### Better / Cleaner Approaches

#### 1. Fixed-Size Array (Fastest in Practice)

Instead of a hash map/object (which has hashing overhead and `Object.keys()` array allocation), use a 26-element array indexed by character code. This is the cleanest and fastest approach for lowercase English letters.

```javascript
var maxFreqSum = function(s) {
    const freq = new Array(26).fill(0);
    for (let i = 0; i < s.length; i++) {
        freq[s.charCodeAt(i) - 97]++;
    }

    let maxVowel = 0;
    let maxConsonant = 0;

    for (let i = 0; i < 26; i++) {
        const isVowel = i === 0 || i === 4 || i === 8 || i === 14 || i === 20; // a, e, i, o, u
        if (isVowel) {
            maxVowel = Math.max(maxVowel, freq[i]);
        } else {
            maxConsonant = Math.max(maxConsonant, freq[i]);
        }
    }

    return maxVowel + maxConsonant;
};

```

* **Why it's better:** Zero object allocation, no `delete` operations (which can de-optimize V8 hidden classes in JavaScript), and direct array indexing.
* **Complexity:** $O(n)$ time, $O(1)$ space.

#### 2. Single-Pass Tracking (No Second Loop)

You can update `maxVowel` and `maxConsonant` on the fly as you count characters, eliminating the need to iterate over keys or delete properties afterward.

```javascript
var maxFreqSum = function(s) {
    const vowels = new Set("aeiou");
    const count = new Map();
    let maxVowel = 0;
    let maxConsonant = 0;

    for (const ch of s) {
        const freq = (count.get(ch) || 0) + 1;
        count.set(ch, freq);

        if (vowels.has(ch)) {
            maxVowel = Math.max(maxVowel, freq);
        } else {
            maxConsonant = Math.max(maxConsonant, freq);
        }
    }

    return maxVowel + maxConsonant;
};

```

* **Why it's better:** Only one pass through `s`, works with any character set (not just `'a'`–`'z'`), and avoids mutating the map with `delete`.
* **Complexity:** $O(n)$ time, $O(1)$ space (for lowercase English letters).

#### Quick Tip on Your Original Code

In your code, `delete count[y]` isn't strictly necessary if you just check whether `z` is a vowel in the last loop (or keep an `if (!vowels.has(z))` check). Avoiding `delete` on plain JS objects is a good habit for V8 performance, as it preserves the object's internal structure.