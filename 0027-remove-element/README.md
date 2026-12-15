# LeetCode 27 — Remove Element

**Difficulty:** Easy  
**Topics:** Array, Two Pointers, In-Place  
**Language:** C++

## Problem Statement

Remove all occurrences of val from nums in-place and return k, the number of elements not equal to val. The first k positions must contain the kept elements.

## Example

```text
Input: nums = [3,2,2,3], val = 3
Output: k = 2, with the first two elements [2,2]
```

## Approach

Use i to scan the vector and j to mark where the next element not equal to val should be written. Copy valid elements forward and return j.

## C++ Solution

```cpp
class Solution {
public:
    int removeElement(vector<int>& nums, int val) {
        int j = 0;

        for(int i = 0; i < nums.size(); i++) {
            if(nums[i] != val) {
                nums[j] = nums[i];
                j++;
            }
        }

        return j;
    }
};
```

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | O(n) | Each required element is processed in a bounded number of passes. |
| Auxiliary Space | O(1) auxiliary space | Excludes the input vector unless otherwise noted. |

## Mistakes and Learning Notes

- Initially reused the condition `nums[i] != 0` from Move Zeroes. This problem asks us to remove val, so the condition must be `nums[i] != val`.
- The pointer j should increase only after a valid element has been copied.
- Return j because it counts the kept elements; it is not necessarily equal to nums.size().

## Key Takeaways

- The same write-pointer pattern can solve different filtering problems.
- Change the condition to match the value the problem asks you to remove.
- The first k positions are what matter; the vector does not need to be physically resized.
