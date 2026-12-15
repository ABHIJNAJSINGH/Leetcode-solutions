# LeetCode 26 — Remove Duplicates from Sorted Array

**Difficulty:** Easy  
**Topics:** Array, Two Pointers, In-Place  
**Language:** C++

## Problem Statement

Given a sorted array nums, remove duplicates in-place so each unique element appears once. Return the number of unique elements.

## Example

```text
Input: nums = [1,1,2,2,3]
Output: k = 3, with the first three elements [1,2,3]
```

## Approach

Because the array is sorted, duplicates are adjacent. Keep j at the index of the last unique value. Scan from i = 1; when nums[i] differs from nums[j], advance j and write nums[i] at the new position. Return j + 1.

## C++ Solution

```cpp
class Solution {
public:
    int removeDuplicates(vector<int>& nums) {
        if(nums.empty()) return 0;

        int j = 0;

        for(int i = 1; i < nums.size(); i++) {
            if(nums[j] != nums[i]) {
                j++;
                nums[j] = nums[i];
            }
        }

        return j + 1;
    }
};
```

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | O(n) | Each required element is processed in a bounded number of passes. |
| Auxiliary Space | O(1) auxiliary space | Excludes the input vector unless otherwise noted. |

## Mistakes and Learning Notes

- Initially considered shifting later elements left whenever a duplicate was found. Repeated shifting is unnecessary and can lead to O(n^2) work.
- Started drafting the loop from i = 0; the first element is already treated as unique, so scanning should start at i = 1.
- Needed to return j + 1, not j, because j is the index of the last unique element while j + 1 is the count.
- The empty-vector case must return 0 before accessing an element.

## Key Takeaways

- Sorted order makes equal values adjacent, so compare the current value with the last unique value.
- j is an index, not a count.
- Return j + 1 for a non-empty vector.
