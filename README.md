# LeetCode 392. Is Subsequence

## Problem Statement
Given two strings `s` and `t`, return `true` if `s` is a **subsequence** of `t`, and `false` otherwise.  
A subsequence of a string is a new string formed by deleting some (possibly zero) characters from the original string without disturbing the relative positions of the remaining characters.

### Example 1
```

Input: s = "abc", t = "ahbgdc"
Output: true

```

### Example 2
```

Input: s = "axc", t = "ahbgdc"
Output: false

````

---

## Approach

This is a classic **two-pointer problem**:
- Use two pointers `i` (for string `s`) and `j` (for string `t`).
- Traverse through `t`, and whenever a character matches `s[i]`, move both pointers forward.
- If not, just move the pointer `j` for `t`.
- If by the end, all characters in `s` are matched (`i == s.length()`), then `s` is a subsequence of `t`.

---

## Code Implementation (C++)

```cpp
class Solution {
public:
    bool isSubsequence(string s, string t) {
        int i = 0, j = 0;
        while (i < s.size() && j < t.size()) {
            if (s[i] == t[j]) {
                i++; // move s pointer when matched
            }
            j++; // always move t pointer
        }
        return i == s.size(); // did we match all of s?
    }
};
````

---

## Complexity Analysis

* **Time Complexity:** `O(|t|)` – we scan through string `t` once.
* **Space Complexity:** `O(1)` – constant extra space.

---

## Notes

* Works efficiently for single queries.
* For multiple queries of different `s` strings on the same large `t`, a **DP preprocessing approach** can be used to speed up lookups.

```

