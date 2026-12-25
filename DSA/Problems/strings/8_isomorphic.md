```js
/**
 * @param {string} s
 * @param {string} t
 * @return {boolean}
 */
var isIsomorphic = function(s, t) {
    let hashST = {}
    let hashTS = {}

    for (let i = 0; i <= s.length; i++){
        let wS = s[i], wT = t[i]
        if (!hashST[wS] && !hashTS[wT]){
            hashST[wS] = wT
            hashTS[wT] = wS
        }

        if (hashST[wS] !== wT || hashTS[wT] !==wS) return false
    }
    return true

};```

# **JavaScript DSA Notes: Isomorphic Strings & Bidirectional Hash Mapping**



Interview concept

Hash Maps · Bijection · Data Structures



Let's build this from the fundamentals so you can apply the same reasoning to other DSA problems, not just Isomorphic Strings.

## **1. Problem understanding**

**LeetCode 205 – Isomorphic Strings**

Two strings `s` and `t` are isomorphic if we can replace every character in `s` with another character to get `t`.

There are two important rules:

1. Every character in `s` must consistently map to the same character in `t`.
2. Two different characters in `s` cannot map to the same character in `t`.

Example:

```
s = "egg"
t = "add"

// e → a
// g → d

Output: true
```

Another example:

```
s = "foo"
t = "bar"

// f → b
// o → a
// o → r  ❌

// o cannot map to both a and r.

Output: false
```

## **2. Understand the mathematical concept: Bijection**

This problem is fundamentally about a **bijection**.

A bijection is a relationship where every element in one set maps to exactly one unique element in another set, and vice versa.

Consider:

**Valid one-to-one mapping**

**String S**

## **a**

## **b**

## **c**

**String T**

## **b**

## **c**

## **a**

a → b, b → c, c → a. All mappings are unique.

Invalid mapping:

```
a → x
b → x  ❌
```

Two source characters are mapping to the same target character.

Therefore, we need to validate both directions:

- Forward: `s → t`
- Reverse: `t → s`

## **3. Why your single hash-map approach fails**

Your original implementation:

```
var isIsomorphic = function(s, t) {
    let hash = {};

    for (let i = 0; i < s.length; i++) {
        if (!hash[s[i]] && !hash[t[i]]) {
            hash[s[i]] = t[i];
            hash[t[i]] = s[i];
        }

        if (
            !hash[s[i]] ||
            !hash[t[i]] ||
            hash[s[i]] !== t[i] ||
            hash[t[i]] !== s[i]
        ) return false;
    }

    return true;
};
```

Let's understand the actual structural problem.

### **Example:&#x20;**`s = "abc", t = "bca"`

Expected mappings:

```
a → b
b → c
c → a
```

Your first iteration:

```
hash['a'] = 'b';
hash['b'] = 'a';
```

Hash:

```
{
    a: "b",
    b: "a"
}
```

Second iteration:

```
s[i] = "b";
t[i] = "c";
```

You want:

```
hash['b'] = 'c';
```

But `hash['b']` already contains `"a"`.

Why?

Because you previously used `b` as a reverse-mapping key.

This is called a **key collision in a shared namespace**.

Important distinction:

The problem isn't that JavaScript objects cannot support bidirectional mappings. They can. The problem is that your two mapping directions are not distinguished.

## **4. Three ways to solve this problem**

### **Approach 1: Two hash maps (recommended)**

Best for interviews

```
var isIsomorphic = function(s, t) {
    let mapST = {};
    let mapTS = {};

    for (let i = 0; i < s.length; i++) {
        let a = s[i];
        let b = t[i];

        if (
            (mapST[a] !== undefined && mapST[a] !== b) ||
            (mapTS[b] !== undefined && mapTS[b] !== a)
        ) {
            return false;
        }

        mapST[a] = b;
        mapTS[b] = a;
    }

    return true;
};
```

Why does this work?

| Map     | Responsibility                       |
| ------- | ------------------------------------ |
| `mapST` | Source character to target character |
| `mapTS` | Target character to source character |

Each map has its own namespace.

### **Approach 2: One hash map with prefixed keys**

If you prefer a single object, you can separate the keys by direction.

```
var isIsomorphic = function(s, t) {
    let hash = {};

    for (let i = 0; i < s.length; i++) {
        let source = "s_" + s[i];
        let target = "t_" + t[i];

        if (
            (hash[source] !== undefined && hash[source] !== t[i]) ||
            (hash[target] !== undefined && hash[target] !== s[i])
        ) {
            return false;
        }

        hash[source] = t[i];
        hash[target] = s[i];
    }

    return true;
};
```

Example hash:

```
{
    s_a: "b",
    t_b: "a",
    s_b: "c",
    t_c: "b"
}
```

Notice that `s_b` and `t_b` are independent keys.

### **Approach 3: Character index mapping**

Another useful technique is to compare the previous occurrence patterns.

```
var isIsomorphic = function(s, t) {
    let mapS = {};
    let mapT = {};

    for (let i = 0; i < s.length; i++) {
        if (mapS[s[i]] !== mapT[t[i]]) {
            return false;
        }

        mapS[s[i]] = i + 1;
        mapT[t[i]] = i + 1;
    }

    return true;
};
```

Here, instead of storing characters, we store their most recent occurrence index.

For example:

```
s = "paper"
t = "title"
```

Both strings have the same occurrence pattern:

```
p a p e r
1 2 1 4 5

t i t l e
1 2 1 4 5
```

This is another way of checking the same structural relationship.

## **5. JavaScript concepts you should understand**

### **A. Object keys are unique**

```
let obj = {};

obj.a = "b";
obj.a = "c";

console.log(obj);
```

Output:

```
{ a: "c" }
```

The second assignment overwrites the first.

JavaScript objects don't maintain separate entries for forward and reverse relationships unless you give them separate keys.

### **B. Truthy vs. undefined**

Your original code uses:

```
if (!hash[s[i]])
```

This checks whether the retrieved value is falsy, not whether the property exists.

Consider:

```
let hash = {
    a: ""
};

console.log(!hash.a); // true
```

But the property `a` exists!

Prefer:

```
Object.hasOwn(hash, "a");
```

Or:

```
hash.a !== undefined;
```

The first is more reliable for checking property existence.

### **C. Why&#x20;**`Map`**&#x20;can be useful**

JavaScript also provides a dedicated `Map` data structure.

```
let map = new Map();

map.set("a", "b");

console.log(map.has("a")); // true
console.log(map.get("a")); // b
```

For DSA, `Map` is often useful because it has explicit methods for checking keys and retrieving values.

## **6. Complexity analysis**

Let `n` be the length of the input strings.

| Approach              | Time | Space |
| --------------------- | ---- | ----- |
| Two hash maps         | O(n) | O(k)  |
| One map with prefixes | O(n) | O(k)  |
| Last occurrence index | O(n) | O(k)  |

Here, `k` is the number of distinct characters. With a fixed character set, auxiliary space is O(1).

## **7. When should you recognise this pattern?**

This concept appears in several DSA problems.

| Problem                  | Underlying concept          |
| ------------------------ | --------------------------- |
| Isomorphic Strings       | Bidirectional mapping       |
| Word Pattern             | Bijection                   |
| Two Sum                  | Hash map lookup             |
| Find and Replace Pattern | Character mapping           |
| Group Anagrams           | Frequency/signature mapping |

Useful LeetCode practice:

- [205. Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/?utm_source=chatgpt.com)
- [290. Word Pattern](https://leetcode.com/problems/word-pattern/?utm_source=chatgpt.com)
- [890. Find and Replace Pattern](https://leetcode.com/problems/find-and-replace-pattern/?utm_source=chatgpt.com)

## **8. Test your understanding**

Try these without running the code first.

**Knowledge check**

0/4 answered

**1. s = 'ab', t = 'cc'. Is this isomorphic?**

True

False

**2. s = 'abc', t = 'bca'. Is this isomorphic?**

True

False

**3. s = 'paper', t = 'title'. Is this isomorphic?**

True

False

**4. What is the main issue with your original single hash?**

JavaScript objects cannot store characters

Forward and reverse mappings share the same key namespace

Hash maps cannot store duplicate values

Check answers

## **9. Final interview notes — remember these**

**Isomorphic Strings — Core revision**

1. Identify whether the problem requires a one-to-one relationship.
2. Check forward mapping consistency.
3. Check reverse mapping uniqueness.
4. Use two maps or one map with namespaced keys.
5. Check key existence properly, not just truthiness.
6. Return false immediately when a mapping conflicts.

**Golden rule:**

A one-to-one mapping requires uniqueness in both directions. A reverse mapping is a separate relationship, not necessarily the inverse assignment stored in the same key space.

**My suggestion:** Before moving to the next problem, implement the two-map solution from memory and explain why each map exists. That explanation is more valuable in an interview than simply memorising the code.