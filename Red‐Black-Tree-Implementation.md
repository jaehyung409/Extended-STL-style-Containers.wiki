# Red-Black Tree

## Summary: Balanced Binary Tree (Loose Balancing → Fast Insertion/Deletion)

### Background:

- **Binary Tree**: A hierarchical data structure where each node has at most two children.
- **Node Structure**

Red-Black Trees maintain all fundamental operations—**find, insert, erase**—in **O(log n) time**. 
Unlike **AVL trees**, which enforce strict balancing, Red-Black Trees allow a more relaxed balancing approach. 
As a result, lookup operations may be slightly slower than in AVL trees, but insertions and deletions are more efficient.

Due to this characteristic, many developers and container implementations—such as **C++ STL’s `set` and `map`—use Red-Black Trees internally.

---

## How Red-Black Trees Maintain Balance

Red-Black Trees maintain balance using **five rules** and two key operations: **Rotation** and **Re-coloring**.

Each node in a Red-Black Tree is assigned one of two colors: **Red** or **Black**. To maintain balance, the following properties must always hold:

1. Every node is either **Red** or **Black**.
2. The **root node** is always **Black**.
3. **Red nodes cannot have Red children** (no two consecutive Red nodes).
4. Every path from a given node to its descendant **NULL (or NIL) nodes** must contain the **same number of Black nodes**.
5. Every leaf node (NULL or NIL node) is considered **Black**.

To enforce these rules, most implementations use a **NIL node** at leaf positions. However, in **STL-style implementations**, we use `nullptr` for leaf nodes while maintaining a **special NIL node** for tracking the first, last, and root nodes.

---

## NIL Node in Red-Black Tree

- **NIL Node Color**: Always **Black**.
- **Functionality**:
  - Directly linked to the **final node** (last element of the tree).
  - **Parent node of the root** (helps in tree balancing).
  - **Left child of the first node**.
  - **Right child of itself (loopback)**.
- **Leaf nodes**: Regular leaf nodes do **not** use NIL but instead point to `nullptr` (which is considered **Black**).

This design helps satisfy Red-Black Tree properties while maintaining an efficient STL-style implementation. Additionally, this structure facilitates easier iterator operations. 

---

## Insertion in a Red-Black Tree

Insertion follows a structured process to maintain Red-Black properties. The key rule is:

### **All newly inserted nodes are initially Red.**

This ensures that the tree structure remains mostly intact, and only **local modifications** are needed to restore balance. There are **three main cases** for insertion handling, involving:

1. **Uncle Node is Red → Re-coloring**
2. **Uncle Node is Black & Triangle Formation → Rotation & Re-coloring**
3. **Uncle Node is Black & Straight Formation → Rotation**

Each case uses either **rotation** (single or double) or **re-coloring** to restore balance without violating Red-Black rules.

---

This is still a work in progress, and more details on rotations and insertions will be added soon.

