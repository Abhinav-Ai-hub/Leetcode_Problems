# 938. Range Sum of BST

🔗 **LeetCode Problem:** [938. Range Sum of BST](https://leetcode.com/problems/range-sum-of-bst/)

**Difficulty:** Easy  
**Topics:** Binary Tree, Binary Search Tree, DFS, Recursion, Tree Traversal

---

## 1. Problem Description

Given the root node of a **Binary Search Tree (BST)** and two integers `low` and `high`, return the sum of all node values that lie within the inclusive range `[low, high]`.

A node contributes to the sum if:

\[
low \leq node.val \leq high
\]

### Example 1

**Input:**
```text
root = [10,5,15,3,7,null,18]
low = 7
high = 15
```

**Output:**
```text
32
```

**Explanation:**

The values within the range `[7, 15]` are:

```text
7 + 10 + 15 = 32
```

### Example 2

**Input:**
```text
root = [10,5,15,3,7,13,18,1,null,6]
low = 6
high = 10
```

**Output:**
```text
23
```

**Explanation:**

The values within the range `[6, 10]` are:

```text
6 + 7 + 10 = 23
```

---

## 2. Intuition

Whenever a problem mentions a **Binary Search Tree (BST)**, one of the first questions should be:

> Can we use the BST property to avoid visiting unnecessary nodes?

Recall the fundamental BST property:

- All values in the left subtree are smaller than the root.
- All values in the right subtree are greater than the root.

### Key Observation: BST Pruning

We can use this property to eliminate entire subtrees that cannot contain valid answers.

**Case 1: Current node value is smaller than `low`.**

```java
root.val < low
```

Since every value in the left subtree is even smaller, there is no possibility of finding a valid value there.

Therefore, we only explore the right subtree.

**Case 2: Current node value is greater than `high`.**

```java
root.val > high
```

Since every value in the right subtree is even greater, that entire subtree can be ignored.

Therefore, we only explore the left subtree.

**Case 3: Current node value lies within the range.**

```java
low <= root.val && root.val <= high
```

The current node contributes to the sum, and we explore both subtrees because either side may contain additional valid values.

---

## 3. Approach: DFS with BST Pruning

We use **Depth First Search (DFS)** through recursion while taking advantage of the BST property.

### Algorithm

1. If the current node is `null`, return `0`.
2. If `root.val < low`, skip the left subtree and recursively explore only the right subtree.
3. If `root.val > high`, skip the right subtree and recursively explore only the left subtree.
4. Otherwise:
   - Include the current node's value.
   - Recursively explore the left subtree.
   - Recursively explore the right subtree.
5. Return the accumulated sum.

### Decision Table

| Condition | Action |
|---|---|
| `root == null` | Return `0` |
| `root.val < low` | Explore right subtree only |
| `root.val > high` | Explore left subtree only |
| `low <= root.val <= high` | Add current value and explore both subtrees |

---

## 4. Java Solution

```java
class Solution {
    private int sum = 0;// As in this case the sum is not recursively made 0 so thats why we dont have to fear the sum+=bst(); so simple calling of the function also does the same task.

    public int rangeSumBST(TreeNode root, int low, int high) {
        if (root == null) return 0;
        if (root.val >= low && root.val <= high) sum += root.val;
        rangeSumBST(root.left, low, high);
        rangeSumBST(root.right, low, high);
        return sum;
    }
}
```

---

## 5. Code Explanation

### Case 1: Empty Node

```java
if (root == null) {
    return 0;
}
```

If the current node is `null`, there is nothing to calculate. Therefore, return `0`.

### Case 2: Current Value Is Smaller Than Low

```java
if (root.val < low) {
    return rangeSumBST(root.right, low, high);
}
```

Since the current value is smaller than the required range, all values in its left subtree will also be smaller.

We skip the left subtree completely and explore only the right subtree.

### Case 3: Current Value Is Greater Than High

```java
if (root.val > high) {
    return rangeSumBST(root.left, low, high);
}
```

Since the current value is greater than the required range, all values in its right subtree will also be greater.

We skip the right subtree and explore only the left subtree.

### Case 4: Current Value Lies Within the Range

```java
return root.val
        + rangeSumBST(root.left, low, high)
        + rangeSumBST(root.right, low, high);
```

This is the most important part of the solution.

We perform three operations:

1. Add the current node's value.
2. Calculate the sum of the valid values in the left subtree.
3. Calculate the sum of the valid values in the right subtree.

Finally, all three results are added together.

**Important:** We do not need a separate `sum` variable because recursion returns the sum of each subtree directly.

---

## 6. Complexity Analysis

Let:

- `N` = Total number of nodes.
- `H` = Height of the BST.
- `V` = Number of nodes actually visited after pruning.

### Time Complexity

**Worst Case: O(N)**

In the worst case, we may need to visit every node.

**With Pruning: O(V)**

We only process nodes that are reached during traversal. Entire subtrees can be skipped when their values cannot contribute to the answer.

Here, `V <= N`.

### Space Complexity

**O(H)**

The recursive calls consume stack space proportional to the height of the tree.

| Tree Structure | Space Complexity |
|---|---|
| Balanced BST | O(log N) |
| Skewed BST | O(N) |

---

## 7. Pattern Recognition: When to Use This Approach?

Whenever you encounter the following characteristics in a problem:

- Binary Search Tree (BST).
- Range-based conditions (`low`, `high`).
- Finding the sum or count of qualifying nodes.
- Searching for values within a specific range.
- Possibility of eliminating entire subtrees.

Think about:

**DFS + BST Pruning**

### Similar Problems to Practice

| Problem | Concept |
|---|---|
| [700. Search in a BST](https://leetcode.com/problems/search-in-a-binary-search-tree/) | BST Traversal |
| [235. Lowest Common Ancestor of a BST](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) | BST Properties |
| [669. Trim a BST](https://leetcode.com/problems/trim-a-binary-search-tree/) | BST Pruning |
| [230. Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | Inorder Traversal |
| [270. Closest Binary Search Tree Value](https://leetcode.com/problems/closest-binary-search-tree-value/) | BST Search |

---

## 8. Common Mistakes

❌ **Traversing the entire tree unnecessarily**

Ignoring the BST property and visiting every node even when an entire subtree can be eliminated.

❌ **Ignoring inclusive boundaries**

The valid condition is:

```java
low <= root.val && root.val <= high
```

Values equal to `low` or `high` must also be included.

❌ **Exploring both children unnecessarily**

When `root.val < low` or `root.val > high`, one entire subtree can be safely skipped.

❌ **Using unnecessary global variables**

A separate sum variable is not required because every recursive call returns its own subtree sum.

---

## 9. Revision Notes

### Core Concept

Use BST ordering to eliminate entire subtrees that cannot contain values within the given range.

### Pattern

`BST + DFS + Recursion + Pruning`

### Most Important Rule

| Condition | Direction |
|---|---|
| `root.val < low` | Go Right |
| `root.val > high` | Go Left |
| Otherwise | Include Node + Explore Both |

### Interview Tip

Whenever you encounter a BST problem, ask yourself:

> Can I eliminate an entire subtree using the BST property?

This simple observation can significantly reduce unnecessary traversal.

### One-Line Revision

**Use DFS with BST pruning to skip irrelevant subtrees and calculate the sum of all nodes within the given range.**

---
**Tags:** `#DSA` `#LeetCode` `#Java` `#BinarySearchTree` `#DFS` `#Recursion` `#TreePruning`
