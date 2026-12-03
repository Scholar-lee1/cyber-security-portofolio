# CATEGORY 02: ADVANCED FILE DISCOVERY & OWNERSHIP

**Levels:** Bandit 5–6 (Levels 5 → 6 and 6 → 7)

### 1. Introduction & Objective

As I became more familiar with the Linux filesystem, the next challenge was learning how to locate specific files within larger and more complex directory structures.

The objective of this category was to understand how files can be identified using their properties, including size, executability, ownership, and group association.

### 2. The Journey: Looking Beyond the Obvious

Imagine you have entered a large records facility. You know the information you need is somewhere inside, but there are hundreds of folders and files, and manually opening each one would be inefficient.

You need a better approach.

In these exercises, I moved beyond simply listing directory contents. I learned to search for files using specific conditions, narrowing down the results based on their characteristics.

The challenge became more interesting when the search extended beyond a particular directory to the wider system. At that point, knowing who owned a file and which group it belonged to became important.

This introduced me to a more systematic approach to file discovery and an important aspect of Linux access management.

### 3. Level-by-Level Progression

| Level Transition | Challenge / Learning Focus |
|---|---|
| 5 → 6 | Locating a file within the `inhere` directory using its human-readable content, exact size of 1033 bytes, and non-executable status. |
| 6 → 7 | Locating a file across the server using its owner (`bandit7`), group (`bandit6`), and exact size of 33 bytes. |

### 4. Concepts Learned

- Recursive file searching.
- Filtering files using specific attributes.
- Understanding file sizes and size units.
- Identifying executable and non-executable files.
- Understanding file ownership and group association.
- Searching across directory hierarchies and the wider filesystem.
- Handling permission-related error messages during searches.

### 5. Commands & Their Functions

| Command / Option | Function |
|---|---|
| `find` | Searches for files and directories based on specified conditions. |
| `file` | Identifies a file's type and format. |
| `ls` | Lists files and directories. |
| `cd` | Changes the current working directory. |
| `cat` | Displays file contents. |
| `du` | Estimates disk space used by files and directories. |
| `grep` | Searches text for matching patterns. |
| `-type f` | Restricts a search to regular files. |
| `-size` | Filters files according to size. |
| `-executable` | Matches files that are executable. |
| `!` | Negates a search condition. |
| `-user` | Filters files by their owning user. |
| `-group` | Filters files by their owning group. |
| `2>/dev/null` | Redirects standard error to `/dev/null`, suppressing error messages. |

**Important technical notes:**

- In `-size 1033c`, the `c` specifies that the size is measured in bytes.
- `! -executable` excludes executable files.
- `-user` and `-group` allow searches based on ownership.
- `2>/dev/null` is shell redirection, not a standalone command.

### 6. Security Practice

Practised using file attributes and ownership information to locate specific files within a Linux environment.

The exercises demonstrated how systematic searching can replace manual inspection when working with large directory structures.

### 7. Outcome

Successfully completed both level transitions, gaining practical familiarity with advanced file searching, file attributes, ownership, and group-based identification.

### 8. Key Takeaway

Files can be identified through more than their names and locations. Their size, type, executability, ownership, and other properties provide useful information for locating and managing them.

Understanding these attributes is also essential for maintaining proper access control and investigating unusual files within a system.

### 9. Defensive Security Perspective

**Potential weakness:** Inappropriate file ownership, excessive access permissions, or sensitive files being accessible to unintended users.

**Possible evidence:** File metadata, ownership information, permission settings, and filesystem audit records where enabled.

**Detection:** Regularly inspect file ownership and permissions, investigate unexpected ownership changes, and monitor access to sensitive files.

**Prevention:** Apply least privilege, assign appropriate ownership and group permissions, and regularly audit important system files.

### 10. Lab Reference

The exercises were completed using the official OverTheWire Bandit environment.

Official resource: https://overthewire.org/wargames/bandit/
