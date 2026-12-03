938. Range Sum of BST
🔗 Problem Link: https://leetcode.com/problems/range-sum-of-bst/

Problem Description
Given the root node of a Binary Search Tree (BST) and two integers low and high, return the sum of values of all nodes with a value in the inclusive range [low, high].

A node contributes to the sum if:

low <= node.val <= high
Example 1
Input:
root = [10,5,15,3,7,null,18]
low = 7
high = 15

Output:
32
Explanation:

Values within the range [7,15] are:

7 + 10 + 15 = 32
Example 2
Input:
root = [10,5,15,3,7,13,18,1,null,6]
low = 6
high = 10

Output:
23
Explanation:

Values within the range [6,10] are:

6 + 7 + 10 = 23
Intuition
Whenever a problem mentions a Binary Search Tree (BST), one of the first questions should be:

Can we use the BST property to avoid visiting unnecessary nodes?

Recall the BST property:

Left Subtree Values  < Root Value
Right Subtree Values > Root Value
Key Observation
If:

root.val < low
Then:

All values in the left subtree are even smaller.
Therefore, the left subtree can never contain a valid answer and can be skipped completely.

Similarly, if:

root.val > high
Then:

All values in the right subtree are even larger.
Therefore, the right subtree can also be skipped.

This pruning significantly reduces unnecessary traversal.

Hints for Similar Problems
Important Observations
BST provides sorted ordering.
Entire subtrees can be discarded based on the current node value.
Range-based queries in BST often benefit from pruning.
DFS is usually sufficient when visiting selective nodes.
Common Mistakes
❌ Traversing the entire tree without using BST properties.

❌ Forgetting that the range is inclusive.

low <= value <= high
❌ Exploring both children even when one subtree is guaranteed not to contribute.

Pattern Recognition
If a problem contains:

Binary Search Tree
Range Query
Sum/Count/Search within a range
Need for optimization using BST ordering
Think about:

DFS + BST Pruning
Algorithm
Approach: DFS with BST Pruning
Steps
If the current node is null, return 0.
If node.val < low, ignore the left subtree and search only the right subtree.
If node.val > high, ignore the right subtree and search only the left subtree.
Otherwise:
Include the current node value in the answer.
Explore both left and right subtrees.
Return the accumulated sum.
Why This Works
The BST property guarantees:

left subtree values < node.val
right subtree values > node.val
Whenever a node lies outside the desired range, an entire subtree can be excluded safely.

This ensures:

Every valid node is counted.
No invalid node contributes.
Unnecessary traversal is avoided.
How to Identify This Algorithm in Future Problems
Look for:

BST-based questions
Range constraints (low, high)
Sum or count of qualifying nodes
Possibility of skipping branches
Typical Problems:

Search in BST
Lowest Common Ancestor of BST
Trim BST
Kth Smallest Element in BST
Closest Value in BST
Range Sum Queries in BST
Java Solution
class Solution {
    public int rangeSumBST(TreeNode root, int low, int high) {

        if (root == null) {
            return 0;
        }

        if (root.val < low) {
            return rangeSumBST(root.right, low, high);
        }

        if (root.val > high) {
            return rangeSumBST(root.left, low, high);
        }

        return root.val
                + rangeSumBST(root.left, low, high)
                + rangeSumBST(root.right, low, high);
    }
}
Code Explanation
Case 1: Empty Node
if (root == null)
    return 0;
No contribution to the sum.

Case 2: Value Smaller Than Low
if (root.val < low)
    return rangeSumBST(root.right, low, high);
Skip the entire left subtree because all values there are even smaller.

Case 3: Value Greater Than High
if (root.val > high)
    return rangeSumBST(root.left, low, high);
Skip the entire right subtree because all values there are even larger.

Case 4: Value Inside Range
return root.val
       + rangeSumBST(root.left, low, high)
       + rangeSumBST(root.right, low, high);
Add the current value and explore both sides.

Complexity Analysis
Time Complexity
Worst Case
O(N)
Where N is the number of nodes in the BST.

This occurs when:

Most nodes fall within the range.
The tree is skewed.
Average Case
O(M)
Where M is the number of visited nodes after pruning.

Many branches may never be explored.

Space Complexity
O(H)
Where H is the height of the tree.

Balanced BST
O(log N)
Skewed BST
O(N)
Due to recursion stack usage.

Revision Notes
✅ Core Idea

Use BST ordering to prune entire subtrees that cannot contain valid values.

✅ Pattern

BST + DFS + Pruning
✅ Interview Tip

Whenever you see a BST, ask:

Can I eliminate an entire subtree using BST properties?

✅ Key Rule

node.val < low  → go right
node.val > high → go left
otherwise       → include node and explore both sides
✅ One-Line Revision

Use DFS and BST pruning to skip irrelevant subtrees and sum only values in the given range.

