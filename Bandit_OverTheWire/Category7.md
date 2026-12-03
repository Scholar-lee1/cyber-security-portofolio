# CATEGORY 07 — VERSION CONTROL & RESTRICTED ENVIRONMENTS

**Wargame:** OverTheWire Bandit  
**Level range:** 27–33  
**Transitions covered:** 27→28 through 32→33  
**Core theme:** Git repository investigation, information stored in version history, repository collaboration and restricted shell environments.

---

## 1. Objective

To understand how version-control systems preserve and organise information, how repository configuration affects file tracking, and how restricted command environments influence user interaction.

This category focuses on:
- Cloning and examining Git repositories.
- Investigating previous versions of files.
- Understanding Git branches and tags.
- Understanding ignored files and repository updates.
- Recognising the limitations of restricted shell environments.

## 2. The story — The archive of previous decisions

Imagine that you have reached the facility's central development archive.

Unlike the earlier departments, this archive does not simply store the current state of information. It preserves records of previous changes, different development paths and labelled versions.

A document may have been edited or deleted, but its earlier version could still exist in the archive. Another piece of information may be stored in a separate development branch or attached to a version tag.

You then encounter a different challenge: the archive requires you to submit information rather than simply retrieve it.

Finally, you reach an environment where ordinary commands behave differently because the system restricts how your input is interpreted.

The final stages therefore test two abilities:

1. Investigating how information is preserved and organised.
2. Understanding the behaviour and limitations of the environment through which you interact with a system.

## 3. Level-by-level progression

| Transition | Main challenge | Learning focus |
|---|---|---|
| **27 → 28** | Clone a remote Git repository and inspect its contents | Git basics and repository cloning |
| **28 → 29** | Investigate information that was removed from the current version of a file | Git history and previous commits |
| **29 → 30** | Investigate a repository where the required information is not available on the default branch | Branches and alternate development histories |
| **30 → 31** | Examine information associated with a Git tag | Tags and Git objects |
| **31 → 32** | Submit a required file to a remote repository despite a repository ignore rule | File tracking, `.gitignore`, commits and remote pushes |
| **32 → 33** | Interact with a shell that transforms input into uppercase | Shell behaviour, input handling and environment restrictions |

*The table describes the challenges and learning objectives without reproducing passwords or full solutions.*

## 4. Technical concepts explored

### A. Git repositories and cloning

The first challenge introduces Git as a way to retrieve and work with a repository hosted remotely.

Key concepts:
- Version control.
- Remote repositories.
- Repository cloning.
- Working directories.
- Repository contents.

**Security relevance:** Sensitive information can accidentally be included in source repositories, documentation or project files. Repository access and content must therefore be managed carefully.

### B. Git history and previous commits

The next challenge demonstrates that the current state of a file does not necessarily represent everything stored in its history.

Key concepts:
- Commits.
- Commit history.
- Previous versions of files.
- Tracking changes over time.
- Information that remains in historical records.

**Security relevance:** Removing a password or secret from the latest version of a file does not necessarily remove it from previous commits. Exposed secrets may remain recoverable through repository history.

### C. Git branches

The next challenge explores the existence of multiple development paths within a repository.

Key concepts:
- Branches.
- Default branches.
- Remote branches.
- Independent development histories.
- Switching between branches.

**Security relevance:** Sensitive information may exist in development branches even when it has been removed from the default branch. Repository security reviews should consider the wider repository, not just its main development path.

### D. Git tags

Another challenge introduces tags as references to particular points or objects within a repository.

Key concepts:
- Git tags.
- Lightweight and annotated tags.
- Git objects.
- Version identification.
- Repository metadata.

**Security relevance:** Tags and other repository objects can contain information that is not immediately visible in the current working files. They should be included when investigating a repository for accidental disclosure.

### E. File tracking and remote repository updates

The next challenge changes the direction of interaction: instead of retrieving information, you submit a file to a remote repository.

Key concepts:
- Tracked and untracked files.
- `.gitignore`.
- Staging changes.
- Commits.
- Remote repositories.
- Pushing changes.
- Server-side repository checks.

**Security relevance:** A `.gitignore` file helps prevent selected files from being added accidentally. It is not a security boundary and does not prevent someone from deliberately adding an ignored file.

### F. Restricted shell environments

The final challenge introduces a shell that modifies user input before attempting to execute it.

Key concepts:
- Shell interpreters.
- Input transformation.
- Environment restrictions.
- Special shell parameters.
- Differences between shell interfaces and the underlying execution environment.

**Security relevance:** Input filtering is not equivalent to robust access control. Systems should enforce permissions and restrictions at appropriate operating-system and application boundaries rather than relying only on command filtering.

---

## 5. Commands and technical references

The following commands are relevant to this category. They are supplementary references and should not all be presented as commands personally used unless verified against your own lab notes.

| Command / concept | Purpose |
|---|---|
| `git clone` | Creates a local copy of a remote repository |
| `git status` | Displays the state of the working directory and staging area |
| `git log` | Displays commit history |
| `git show` | Displays information about a commit, tag or other Git object |
| `git diff` | Compares changes between versions or working states |
| `git branch` | Lists or manages branches |
| `git checkout` | Switches branches or restores repository content |
| `git switch` | Switches between branches |
| `git tag` | Lists or manages tags |
| `git add` | Stages changes for a commit |
| `git commit` | Records staged changes in repository history |
| `git push` | Sends local commits to a remote repository |
| `git remote` | Displays or manages remote repository references |
| `git check-ignore` | Identifies which ignore rule applies to a file |
| `cat` | Displays file contents |
| `ls` | Lists directory contents |
| `sh` | Starts a standard shell interpreter |
| `man` | Opens command documentation |

### Important Git concepts

**Repository:** A project directory managed by Git, including its tracked content and history.

**Commit:** A recorded snapshot of changes in a repository.

**Branch:** An independent line of development.

**Tag:** A named reference commonly used to identify a particular version or point in repository history.

**`.gitignore`:** A configuration file specifying files that Git should ordinarily ignore when identifying untracked content.

**Remote:** A reference to another repository, commonly hosted on a server.

**Push:** The process of sending local commits to a remote repository.

---

## 6. Security practice — Repository investigation

This category demonstrates why examining only the current files in a project may not be sufficient when conducting a security review.

| Area investigated | Potential weakness | Defensive response |
|---|---|---|
| Repository contents | Accidental exposure of sensitive information | Review repository contents before publishing |
| Commit history | Previously exposed secrets remain in history | Prevent secret commits and rotate exposed credentials |
| Branches | Sensitive information exists outside the default branch | Review all relevant branches |
| Tags | Information remains in repository metadata | Include tags and repository objects in security reviews |
| Ignore rules | Users assume ignored files are protected | Use proper access controls and secret-management practices |
| Remote updates | Unauthorised or unsafe changes reach a repository | Apply authentication, permissions and review controls |
| Restricted shells | Input filtering provides incomplete protection | Enforce restrictions through operating-system permissions |

### My defensive investigation framework

For each activity, I should be able to answer:

1. **Action:** What did I do?
2. **Weakness:** What repository or shell behaviour made it possible?
3. **Evidence:** What records or traces could the activity leave?
4. **Detection:** How could an administrator identify it?
5. **Prevention:** What control could prevent or limit it?

---

## 7. Learning outcomes

After completing this category, I developed familiarity with:

- Working with remote Git repositories.
- Understanding version-control history.
- Investigating previous commits.
- Understanding branches and tags.
- Recognising the difference between ignored and protected files.
- Staging, committing and pushing repository changes.
- Understanding restricted shell environments.
- Recognising the limitations of input filtering.

## 8. Key takeaway

**The current state of a system does not always reveal its complete history or behaviour.**

Information can remain in previous versions, alternate branches, tags and repository metadata. Likewise, restricting an interface does not automatically secure the system behind it.

A good security practitioner investigates both the visible state of a system and the underlying mechanisms that govern it.

## 9. Completion — OverTheWire Bandit

Completing the final challenge marked the end of the Bandit progression, from the initial Linux environment to repository investigation and restricted shell behaviour.

**Levels completed:** 0–33  
**Final level reached:** Bandit 33  
**Wargame:** OverTheWire Bandit

Official references:

- Level 27 → 28: https://overthewire.org/wargames/bandit/bandit28.html
- Level 28 → 29: https://overthewire.org/wargames/bandit/bandit29.html
- Level 29 → 30: https://overthewire.org/wargames/bandit/bandit30.html
- Level 30 → 31: https://overthewire.org/wargames/bandit/bandit31.html
- Level 31 → 32: https://overthewire.org/wargames/bandit/bandit32.html
- Level 32 → 33: https://overthewire.org/wargames/bandit/bandit33.html

Main resource: https://overthewire.org/wargames/bandit/

---

## 10. Overall reflection

The Bandit wargame provided a practical introduction to several foundational areas of Linux and cybersecurity.

The progression moved through:

1. Linux navigation and file handling.
2. Advanced file discovery and ownership.
3. Text processing, searching and data interpretation.
4. Data transformation and compression.
5. Remote authentication and secure network communication.
6. System behaviour, automation and access control.
7. Version control and restricted environments.

The most important outcome was not simply learning commands, but understanding why they work, what system behaviour they reveal, and how the same knowledge can inform defensive security.

**Guiding principle:** Understand → Build → Observe → Analyse → Defend → Improve.
