# LeetCode 977 — Squares of a Sorted Array

**Difficulty:** Easy  
**Topics:** Arrays, Two Pointers, Sorting  
**Language:** C++

## Problem Statement

Given an integer array `nums` sorted in non-decreasing order, return an array containing the squares of each number, also sorted in non-decreasing order.

## Approach: Two Pointers

Instead of squaring every element and sorting the resulting array, we can solve the problem in **O(n)** time using two pointers.

1. Initialize one pointer at the beginning (`i = 0`) and another at the end (`j = n - 1`).
2. Compare the squares of the elements at both pointers.
3. Place the larger square at the end of the answer array.
4. Move the pointer corresponding to the selected element.
5. Move the answer index backwards.
6. Repeat until all elements have been processed.

This works because the largest absolute value in a sorted array must be at one of its two ends.

## C++ Solution

```cpp
class Solution {
public:
    vector<int> sortedSquares(vector<int>& nums) {
        int i = 0;
        int j = nums.size() - 1;
        int k = nums.size() - 1;

        vector<int> ans(nums.size());

        while(i <= j) {
            if(nums[i] * nums[i] > nums[j] * nums[j]) {
                ans[k] = nums[i] * nums[i];
                i++;
            }
            else {
                ans[k] = nums[j] * nums[j];
                j--;
            }

            k--;
        }

        return ans;
    }
};
```

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | O(n) | Each element is processed once. |
| Auxiliary Space | O(n) | A separate answer vector is created. |

## Mistakes and Learning Notes

During implementation, I encountered the following mistakes:

### 1. Incorrect vector size syntax

**Mistake:**
```cpp
nums.size
```

**Correction:**
```cpp
nums.size()
```

In C++, `size()` is a member function and must be called using parentheses.

### 2. Incorrect loop condition

**Mistake:**
```cpp
for(int i = 0; i > nums.size(); i++)
```

The condition was reversed, so the loop would not execute for a non-empty vector.

**Correction:** Use the correct boundary condition, such as `while(i <= j)` for the two-pointer implementation.

### 3. Misunderstanding the XOR operator

**Mistake:**
```cpp
nums[i] ^ 2
```

In C++, `^` represents bitwise XOR, not exponentiation.

**Correction:**
```cpp
nums[i] * nums[i]
```

### 4. Incorrect swapping approach

Initially, I attempted to rearrange the original array using swapping.

However, this problem requires comparing the absolute values at both ends and placing their squares in sorted order.

**Learning:** Using a separate answer vector and filling it from right to left makes the solution simpler and avoids overwriting original values.

### 5. Understanding pointer movement

The two pointers must move independently depending on which element has the larger square.

- If the left square is larger, increment `i`.
- Otherwise, decrement `j`.
- After placing an element, decrement `k`.

I initially needed help understanding why the answer should be constructed backwards.

## Key Takeaways

- `^` is XOR, not the power operator in C++.
- `vector.size()` is a function call.
- Always verify loop boundary conditions.
- Two pointers can eliminate the need for sorting in certain array problems.
- A sorted array can still have its largest square at either end because negative values become positive after squaring.
- Choosing the correct direction of traversal can prevent unnecessary operations.

**Learning outcome:** Improved understanding of two-pointer traversal, array indexing, vector operations, and constructing a sorted result without an additional sorting step.
