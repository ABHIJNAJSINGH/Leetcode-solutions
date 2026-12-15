# LeetCode 88 — Merge Sorted Array

**Difficulty:** Easy  
**Topics:** Array, Two Pointers, Three Pointers  
**Language:** C++

## Problem Statement

Merge nums2 into nums1, where nums1 has enough trailing space, so that nums1 becomes one sorted array. m and n are the numbers of valid elements in nums1 and nums2.

## Example

```text
Input: nums1 = [1,2,3,0,0,0], m = 3; nums2 = [2,5,6], n = 3
Output: nums1 = [1,2,2,3,5,6]
```

## Approach

Merge from the back so the valid values already in nums1 are not overwritten. Use p1 = m - 1, p2 = n - 1 and w = m + n - 1. Place the larger of nums1[p1] and nums2[p2] at nums1[w]. Continue while p2 >= 0; any remaining nums1 elements are already in the correct positions.

## C++ Solution

```cpp
class Solution {
public:
    void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
        int p1 = m - 1;
        int p2 = n - 1;
        int w = m + n - 1;

        while(p2 >= 0) {
            if(p1 >= 0 && nums1[p1] > nums2[p2]) {
                nums1[w] = nums1[p1];
                p1--;
            }
            else {
                nums1[w] = nums2[p2];
                p2--;
            }

            w--;
        }
    }
};
```

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | O(m + n) | Each required element is processed in a bounded number of passes. |
| Auxiliary Space | O(1) auxiliary space | Excludes the input vector unless otherwise noted. |

## Mistakes and Learning Notes

- Initially redeclared m and n even though they were already function parameters.
- Copied nums2 into the unused tail of nums1 but did not merge in sorted order; concatenating does not guarantee the result is sorted.
- Incremented m inside the copy loop unnecessarily.
- Tried to return m even though the function has return type void.
- In the three-pointer attempt, the pointers p1, p2 and w needed int declarations.
- Wrote an invalid while condition with a semicolon: `while(p2 >= 0;)`; the correct syntax has no semicolon inside the condition.
- Used `nums[w]` instead of `nums1[w]`.
- The loop must continue while p2 >= 0. If p1 becomes negative, remaining nums2 values still need to be copied; if p2 becomes negative, remaining nums1 values are already in place.

## Key Takeaways

- Merge backwards to avoid overwriting unprocessed nums1 values.
- The write pointer w moves left after every placement.
- Only nums2 needs to be exhausted; leftover nums1 values are already correctly positioned.
