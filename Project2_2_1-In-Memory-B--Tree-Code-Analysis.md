# Basic Element of B+ Tree

### Record

```cpp
typedef struct record {
	int value;
} record;
```

This type represents the record to which a given key refers.

### Node

```cpp
typedef struct node {
    void ** pointers;       // Pointer array of record
    int * keys;             
    struct node * parent;   // Point to parent node.
    bool is_leaf;           // 1, if leaf. Otherwise, 0.
    int num_keys;           // Keep track of the number of valid keys.
    struct node * next;     // Used for queue.
} node;
```

This type represents a node in the B+ tree.     
In an internal node, the number of valid pointers is `num_keys + 1`. In a leaf node, number of valid pointers is `num_keys`.

### ORDER

- **Occupancy Invariant** order/2 ≤ (number of entries in any node) ≤ (order - 1)
- In a leaf node, (number of keys) = (number of pointers).
- In an internal node, (number of keys) + 1 = (number of pointers).

# Possible Call Path of the Insert and Delete Operation

## Insert Operation

```mermaid
graph TD

A(insert)-->|Tree does not exist.|nE(start_new_tree)
A-->|Tree exists and leaf node has room.|R(insert_into_leaf)
nE-->make_leaf
A-->|Tree exists and leaf node does not have room.|nR(insert_into_leaf_after_splitting)
nR-->P(insert_into_parent)
P-->|Node is new root.|new(insert_into_new_root)
new-->make_node
P-->|Parent node has room.|insert_into_node
P-->|Parent node does not have room.|nR2(insert_into_node_after_splitting)
nR2-->P
```

## Delete Operation

```mermaid
graph TD

delete-->|The key exists in leaf node.|A(delete_entry)
A-->|The node with the key deleted is root.|adjust_root
A-->|The node satisfies occupancy invariant after remove.|nothing
A-->|not satisfy occupancy invariant after remove.|capa{merge?}
capa-->|Two nodes can be merged without exceeding.|coalesce_nodes
capa-->|Coalescence causes exceeding.|redistribute_nodes
```

# Detail Flow of the Structure Modification

## Split ←  Insertion at full node.

Split occurs when data is inserted in full node (`num_keys` == `order - 1`).  There are two functions that causes the node to be split.

- Insertion at full leaf
    
    ```cpp
    node* insert_into_leaf_after_splitting (node *root, 
    	node *leaf, int key, record *pointer)
    ```
    
1. Create `temp_keys`, `temp_pointers`, which can contain all keys and pointers including the new key and pointer.
Create `new_leaf` node.
2. Move all data of `leaf` to the temporary arrays and insert  `key` and `pointer` at appropriate position into the arrays.
3. Copy the first half of the temporary arrays into `leaf`.
4. Copy the second half into `new_leaf`.
5. Deallocate `temp_keys`, `temp_pointers`.
6. Set parent of `new_leaf` as the parent of `leaf`.
7. Insert the new key(the first key of `new_leaf`) and new pointer(`new_leaf`) into parent.
- Insertion at full node
    
    ```cpp
    node* insert_into_node_after_splitting (node *root,
    	node *old_node, int left_index, int key, node *right)
    ```
    
1. Create `temp_keys`, `temp_pointers`, which can contain all keys and pointers including the new key and pointer.
Create `new_node`.
2. Move all data of `node` to the temporary arrays and insert `key` and pointer(`right`) at appropriate position.
3. Copy the first half of the temporary arrays into `old_node`.
4. The middle of `temp_keys` is a new key that will be inserted into parent node.
5. Copy the rest into `new_node`.
6. Deallocate `temp_keys`, `temp_pointers`.
7. Set parent of `new_node` and pointers moved into `new_node`.
8. Insert the new key and new pointer(`new_node`) into parent.

      

## Merge ← Deletion at a small node which has a small sibling.

Merge occurs when the number of keys at the node after deletion is smaller than the minimum number of keys (`num_keys` < `order - 1`) and the sum of the number of pointers does not exceed maximum number of pointers.

```cpp
node* coalesce_nodes(node * root, node * n,
	node * neighbor, int neighbor_index, int k_prime)
```

1. If `n` is leftmost child, in other words, `neighbor` is right to `n`, swap `n` and `neighbor`.
2. If `n` is internal 
    1. Append `k_prime` to `neighbor`.
    2. Append all data of `n` to `neighbor`.
    3. Modify parent of appended pointer.
3. If `n` is leaf node
    1. Append all data of `n` to `neighbor`.
    2. Modify right sibling of `neighbor`.
4. Delete `k_prime` and `n` in `n->parent` and deallocate n.

     

## Redistribution ← Deletion at small node which has a big sibling.

Merge occurs when the number of keys at the node after deletion is smaller than the minimum number of keys (`num_keys` < `order - 1`) and the sum of the number of pointers does not exceed maximum number of pointers.

```cpp
node * redistribute_nodes(node * root, node * n, node * neighbor,
	int neighbor_index, int k_prime_index, int k_prime)
```

1.  `n` is not leftmost child.
    1. Make the room for 1 key and 1 pointer in `n`.
    2. Move the last key and pointer of `neighbor` to `n`.
2.  `n` is leftmost child.
    1. Pull the first key and pointer of  `neighbor` to `n`.
    2. Fill the room for the moved key and pointer in `neighbor`.
3. Modify `num_keys` in `n` and `neighbor`.

# Naive Designs or Required Changes for Building On-Disk B+ Tree

## Page Format in Index Management Layer

A page is treated as a node. There are 4 types of page.

- Header page
The first page of a data file (offset 0-4095). Contains metadata.
    - [0-7]: First free page number
    - [8-15]: Number of pages
    - [16-23]: Root page number
- Free page
    - [0-7]: Next free page number
- Internal page    
Contains not variable length fields.
    - [0-127]: Page header
        - [0-7]: Parent page number + [8-11]: Is leaf + [12-15]: number_of_keys
        - [120-127]: One more page number. Cover leftmost key range.
    - [128-4095]: Branching factors.
        - Branch(16B) = Key(8B) + Page number(8B)
- Leaf page    
A slotted page. Contains the fixed size of key and variable size of value.
    - [0-127]: Page header
    Similar to the header in internal page.
        - [0-7]: Parent page number + [8-11]: Is leaf + [12-15]: number_of_keys
        - [112-119]: Amount of free space. Initially, 3968 (PAGE_SIZE - page header size).
        - [120-127]: Right sibling page number
    - [128-4095]: Slot and value
        - Slot 12B = key(8B) + size of value(2B) in-page offset of value (2B)
        - 50 ≤ (size of value) ≤ 112

     

## Some Changes

##### Page is on disk.

Unlike `node`, page is on disk. Therefore, to read or write a page, API served by disk space management layer should be called. Before use of a page, `file_read_page` will be called and after modification of the page, `file_write_page()` will be called.      

All update operations (insert, delete) will be applied to data files as an operation unit. It means  one update operation changes the data file layout correctly. 

##### Rules for Leaf Page    

Leaf page contains variable size of values, so there are some changes for insertion and deletion.

- Insertion rule
    - Enough free space to insert
        - Nothing to do.
    - No room for the new record
        - Need to be split.
        - (split point) = (the first record that is equal to greater than 50% of page body)
        - Move all records after the split point including that record to the new leaf page.
- Deletion Rule
    - Free space < threshold (2500B)
        - Nothing to do
    - Free space ≥ threshold
        - The target leaf page should be merged or redistributed.
        - Merge
            - Occur when the sibling has enough free space.
        - Redistribute
            - Occur only when it cannot be merged.
            - Pull some record from the sibling page until (free space) < (threshold)

##### Rules for Internal Pages    
There are no variable length fields in internal pages, so the algorithm is not changed.

     

## API

- `int64_t open_table (char *pathname)`
    - Open existing data file using `pathname` or create a new one if not existed.
    - If success, return **unique table id**, which represents the own table in this database.
    - If failure, return negative value.
- `int db_insert (int64_t table_id, int64_t key, char *value, uint16_t val_size)`
    - Insert `key` and `value` to data file at the right place.
    - If success, return 0. Otherwise, return non-zero value.
- `int db_find (int64_t table_id, int64_t key, char *ret_val, uint16_t *val_size)`
    - Find `key` and store matched value and size in `ret_val` and `val_size` if `key` exists.
    - If success, return 0. Otherwise, return non-zero value.
- `int db_delete (int64_t table_id, int64_t key)`
    - Find `key` and delete it if found.
    - If success, return 0. Otherwise, return non-zero value.
- `int init_db()`
    - Initialize the database management system.
    - (The total number of tables) < 20.
    - If success, return 0. otherwise, return non-zero value.
- `int shutdown_db()`
    - Shutdown the database management system.
    - If success, return 0. Otherwise, return non-zero value.