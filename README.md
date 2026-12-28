# Binary trees

Binary trees and binary search trees in C: creating, traversing, measuring, checking and rotating them. Each function has its own file.

Built for the ALX Software Engineering programme.

## Example

```c
#include <stdio.h>
#include "binary_trees.h"

void print_number(int n)
{
	printf("%d ", n);
}

int main(void)
{
	bst_t *tree = NULL;
	int values[] = {98, 402, 12, 46, 128};
	size_t i;

	for (i = 0; i < 5; i++)
		bst_insert(&tree, values[i]);

	binary_tree_inorder(tree, print_number);
	printf("\nheight: %lu\n", (unsigned long)binary_tree_height(tree));
	binary_tree_delete(tree);
	return (0);
}
```

Save it as `example.c` in the project folder. Build it with the files it uses, with GCC on Linux:

```bash
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 example.c 0-*.c 3-*.c 7-*.c 9-*.c 111-*.c -o example
./example
```

```text
12 46 98 128 402 
height: 2
```

## Functions

The number is the start of the file name.

**Build and delete**

| File | Function | Does |
| --- | --- | --- |
| 0 | `binary_tree_node` | Creates a node |
| 1, 2 | `binary_tree_insert_left`, `binary_tree_insert_right` | Insert a child and push the existing one down |
| 3 | `binary_tree_delete` | Frees the whole tree |
| 111 | `bst_insert` | Inserts a value into a binary search tree, ignoring duplicates |

**Traverse**

| File | Function | Order |
| --- | --- | --- |
| 6 | `binary_tree_preorder` | Node, left, right |
| 7 | `binary_tree_inorder` | Left, node, right |
| 8 | `binary_tree_postorder` | Left, right, node |
| 101 | `binary_tree_levelorder` | Level by level, using a queue |

**Measure**

| File | Function | Returns |
| --- | --- | --- |
| 9, 10 | `binary_tree_height`, `binary_tree_depth` | Edges down to the deepest leaf, or up to the root |
| 11 | `binary_tree_size` | Number of nodes |
| 12, 13 | `binary_tree_leaves`, `binary_tree_nodes` | Nodes without children, and nodes with at least one |
| 14 | `binary_tree_balance` | Left height minus right height |

**Check**

| File | Function | True when |
| --- | --- | --- |
| 4, 5 | `binary_tree_is_leaf`, `binary_tree_is_root` | The node has no children, or no parent |
| 15 | `binary_tree_is_full` | Every node has zero or two children |
| 16 | `binary_tree_is_perfect` | It is full and all leaves are on the same level |
| 102 | `binary_tree_is_complete` | Every level is filled from the left |
| 110 | `binary_tree_is_bst` | It is a valid binary search tree |

**Find and rotate**

| File | Function | Returns |
| --- | --- | --- |
| 17, 18 | `binary_tree_sibling`, `binary_tree_uncle` | The sibling, or the parent's sibling |
| 100 | `binary_trees_ancestor` | The lowest common ancestor of two nodes |
| 103, 104 | `binary_tree_rotate_left`, `binary_tree_rotate_right` | The new root after the rotation |

`135-O` holds the Big O answers for the binary search tree questions.

## Known limits

- `binary_tree_insert_left` and `binary_tree_insert_right` add the node but return `NULL` instead of a pointer to it. Read it from `parent->left` or `parent->right`.
- Some helpers are defined in more than one file, so these files cannot be linked together: 9 with 14, and 101 with 102.
- The programs in `tests/` call `binary_tree_print`, a helper supplied by the course that is not in this repository.
- `array_to_bst`, `bst_search` and `bst_remove` are declared in the header but not written yet.

## Author

[Marwan Mostafa](https://github.com/Marwan-Mostafa)
