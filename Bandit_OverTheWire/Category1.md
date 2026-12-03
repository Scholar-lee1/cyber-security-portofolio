# CATEGORY 01: ENTERING & EXPLORING THE LINUX ENVIRONMENT

**Levels:** Bandit 0–4 (Levels 0 → 1 through 4 → 5)

### 1. Introduction & Objective

Every interaction with a computer system begins with understanding how to access it and navigate its environment.

The objective of this category was to develop foundational Linux command-line skills, establish remote access, explore the filesystem, and learn how to locate and read files with different names and characteristics.

### 2. The Journey: Finding My Way Around

Imagine arriving at an unfamiliar facility. Before you can accomplish anything meaningful, you need to gain authorized entry, understand your surroundings, identify the available resources, and learn how to locate what you need.

That was essentially the experience of these first five Bandit challenges.

I began by establishing a remote connection to the Linux environment. Once inside, I explored the home directory and learned how to identify and read files.

However, not every file was presented in a straightforward way. I encountered filenames beginning with special characters, filenames containing spaces, hidden files, and files whose contents were not immediately identifiable.

Each challenge introduced a different aspect of interacting with the Linux filesystem.

### 3. Concepts Learned

- Remote system access through SSH.
- Basic filesystem navigation.
- Listing and inspecting directory contents.
- Reading files from the command line.
- Handling filenames containing special characters and spaces.
- Identifying hidden files.
- Recognising file types and human-readable content.

### 3. Level-by-Level Progression

| Level Transition | Challenge / Learning Focus |
|---|---|
| 0 → 1 | Establishing remote access and reading a file. |
| 1 → 2 | Accessing a file whose name begins with a hyphen (`-`). |
| 2 → 3 | Handling filenames containing spaces. |
| 3 → 4 | Locating hidden files within a directory. |
| 4 → 5 | Identifying a human-readable file among several files. |

**Progression Insight**

The exercises moved from basic remote access to increasingly specific file identification challenges. They demonstrated that accessing information is not always straightforward; understanding filenames, directory structures, hidden files, and file types is equally important.

### 4. Commands & Their Functions

| Command / Syntax | Function |
|---|---|
| `ssh` | Establishes a secure remote connection to another system. |
| `ls` | Lists files and directories. |
| `ls -a` | Displays all directory entries, including hidden files. |
| `cd` | Changes the current working directory. |
| `cat` | Displays the contents of a file. |
| `file` | Identifies the type of a file. |

**Practical command-line techniques**

- `./-` — References a file named `-` using its relative path, avoiding its interpretation as a command option.
- Quotation marks (`" "`) — Allow filenames containing spaces to be treated as a single argument.

### 5. Security Practice

Practised accessing an authorised remote Linux environment, inspecting directory contents, locating files, and retrieving information through command-line utilities.

The exercises also demonstrated how filenames, hidden-file conventions, and file characteristics affect the way users interact with a filesystem.

### 6. Outcome

Successfully completed the first five Bandit transitions, developing foundational familiarity with remote Linux access, filesystem navigation, file inspection, and basic file identification.

### 7. Key Takeaway

Working with Linux requires more than knowing commands. It requires understanding how the filesystem is organised and how the command interpreter processes filenames and arguments.

These foundational skills are useful in system administration, troubleshooting, and security assessment.

### 8. Defensive Security Perspective

**Potential weakness:** Sensitive information stored in files that are unnecessarily accessible to users.

**Possible evidence:** File metadata, access records where auditing is enabled, and unexpected file contents.

**Detection:** Review file access, ownership, permissions, and unusual filesystem activity.

**Prevention:** Apply appropriate access permissions, restrict sensitive information, and follow the principle of least privilege.

### 9. Lab Reference

The exercises were completed using the official OverTheWire Bandit environment.

Official resource: https://overthewire.org/wargames/bandit/
