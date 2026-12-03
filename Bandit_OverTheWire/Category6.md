# CATEGORY 06 — SYSTEM BEHAVIOUR, AUTOMATION & ACCESS CONTROL

**Wargame:** OverTheWire Bandit  
**Level range:** 17 → 27  
**Transitions covered:** 17→18 through 26→27  
**Core theme:** Understanding how Linux handles changing files, login sessions, privileged programs, scheduled tasks, authentication and restricted environments.

---

## 1. Objective

To investigate how Linux systems behave beyond basic file and directory operations.

This category focuses on:
- Comparing file versions and identifying changes.
- Understanding login shells and session behaviour.
- Examining special file permissions and user identities.
- Investigating scheduled tasks and automated scripts.
- Understanding authentication weaknesses.
- Exploring restricted shells and privileged executables.

## 2. The story — Inside the operations centre

Imagine that you have moved beyond the storage and communication departments of a facility. You are now inside its operations centre.

The facility has programmes that run automatically, accounts with different privileges, scheduled activities and services that require authentication.

Some programmes operate with permissions beyond those of the person who launches them. Others execute without anyone manually starting them. Certain accounts are restricted to particular environments.

Your task is no longer simply to locate information. You must understand **how the system behaves, what authority each process has, and which rules control its actions.**

This is where system administration and security analysis begin to meet.

## 3. Level-by-level progression

| Transition | Challenge encountered | Main learning focus |
|---|---|---|
| **17 → 18** | Identify the only changed line between two password files | File comparison and change detection |
| **18 → 19** | Retrieve information despite a login configuration that immediately logs out the SSH session | SSH behaviour and shell startup configuration |
| **19 → 20** | Investigate a special executable that provides access to an operation under another user identity | Setuid permissions and effective user identity |
| **20 → 21** | Understand a setuid program that communicates with a service on a specified local port | Local network communication and process interaction |
| **21 → 22** | Investigate a programme that runs automatically at regular intervals | Cron configuration and scheduled tasks |
| **22 → 23** | Examine another scheduled programme and understand how its script determines its output location | Script interpretation, variables and automated processing |
| **23 → 24** | Study a scheduled process that executes submitted shell scripts and removes them after execution | Script creation, execution permissions and automation |
| **24 → 25** | Examine a local authentication service requiring a password and a four-digit PIN | Authentication security and brute-force resistance |
| **25 → 26** | Investigate an account that uses a different shell from the usual Bash environment | Shell behaviour, terminal interaction and restricted environments |
| **26 → 27** | Continue after obtaining a shell and investigate the next access boundary | Privileged executables and controlled command execution |

*The table describes the learning challenges, not the solutions or credentials.*

## 4. Technical concepts explored

### A. File comparison and integrity

The first challenge introduces the need to compare two versions of a file.

Key concepts:
- Identifying changes between files.
- Understanding why changes matter.
- Recognising file comparison as a basic integrity-checking technique.

**Security relevance:** Comparing file versions can help administrators investigate unexpected modifications to configuration files, scripts and other important system resources.

### B. SSH sessions and shell configuration

The next challenge demonstrates that successful SSH authentication does not necessarily guarantee a usable interactive session.

Key concepts:
- SSH remote login.
- Shell startup configuration.
- Login behaviour.
- Interactive versus non-interactive command execution.

**Security relevance:** Login scripts and shell configurations influence what happens when users access a system. They should be reviewed and protected against unauthorised modification.

### C. Special permissions and user identity

The next stages introduce executables with special permissions.

Key concepts:
- File ownership.
- Ordinary Linux permissions.
- Setuid permission.
- Effective user identity.
- Privileged command execution.

**Security relevance:** A programme with elevated privileges can perform operations that its launching user ordinarily cannot. Such executables must be carefully reviewed because mistakes can create privilege-escalation risks.

### D. Local services and process communication

One challenge combines a privileged executable with a local network service.

Key concepts:
- Localhost.
- TCP ports.
- Client-server communication.
- Listening services.
- Process interaction.
- Unix job control.

**Security relevance:** Administrators need to understand which services are listening, what they accept, and whether their authentication and permission boundaries are appropriate.

### E. Scheduled tasks and automation

Three consecutive challenges explore cron and automatically executed scripts.

Key concepts:
- Cron as a time-based job scheduler.
- Cron configuration files.
- Scheduled commands.
- Shell scripts.
- Script permissions.
- Environment variables.
- Automated file processing.

**Security relevance:** Automated tasks can become security risks when they execute scripts from locations that unauthorised users can modify, use excessive privileges or process untrusted input.

### F. Authentication security

One challenge examines a service that requires both a known password and a four-digit PIN.

Key concepts:
- Authentication factors.
- PIN-based authentication.
- Brute-force attacks as a security concept.
- Rate limiting.
- Authentication monitoring.

**Security relevance:** A short numeric code has a limited number of possible combinations. Real systems should use appropriate rate limits, monitoring and stronger authentication controls.

*The lab demonstrates the weakness conceptually; this portfolio does not reproduce brute-force scripts or instructions.*

### G. Restricted shells and privileged execution

The final two transitions explore a non-standard login shell and a privileged helper executable.

Key concepts:
- Different types of shells.
- Terminal behaviour.
- Restricted environments.
- Shell execution context.
- Privileged helper programmes.
- Access-control boundaries.

**Security relevance:** Restricting a user's shell is not, by itself, a complete security boundary. Permissions and access controls must also be enforced by the operating system and the applications involved.

---

## 5. Commands and technical references

The commands below are a **reference list** for understanding the category. They should not automatically be presented as commands personally executed during the challenge.

| Command / tool | Purpose | Related area |
|---|---|---|
| `diff` | Compares files and displays differences | File comparison |
| `cat` | Displays file contents | File inspection |
| `grep` | Searches text for matching patterns | Text searching |
| `ssh` | Establishes a secure remote connection | Remote access |
| `ls` | Lists directory contents | File navigation |
| `id` | Displays user and group identity information | User identity |
| `pwd` | Displays the current working directory | Shell navigation |
| `chmod` | Changes file permissions | Access control |
| `nc` | Provides network connection functionality | Local communication |
| `bash` | Runs the Bash shell | Shell behaviour |
| `screen` | Provides terminal session management | Process interaction |
| `tmux` | Manages terminal sessions and windows | Process interaction |
| `cron` | Runs scheduled tasks | Automation |
| `crontab` | Manages cron schedules | Automation |
| `more` | Displays text one screen at a time | Terminal interaction |
| `vi` | Opens a text editor | Terminal interaction |
| `whoami` | Displays the current effective username | User identity |
| `md5sum` | Calculates an MD5 checksum | Script and data inspection |

**Additional shell concepts:**

- `&` — runs a command in the background.
- `jobs` — displays jobs associated with the current shell.
- `bg` — resumes a stopped job in the background.
- `fg` — brings a job to the foreground.
- `man 5 crontab` — opens the manual page describing the crontab file format.

**Documentation rule:** In the final portfolio README, keep two separate records:
1. Commands personally used and verified during the lab.
2. Supplementary commands and concepts obtained from official documentation or further study.

---

## 6. Security practice — From observation to defence

This category reinforces an important principle: a system can have well-organised files and still contain weaknesses in its permissions, processes or automation.

| Area investigated | Potential weakness | Defensive response |
|---|---|---|
| File comparison | Unauthorised file modification | File integrity monitoring |
| SSH and shell configuration | Unsafe login configuration | Protect and review shell startup files |
| Setuid executables | Excessive privileges | Audit special permissions and apply least privilege |
| Local services | Weak service access controls | Restrict service access and monitor connections |
| Cron jobs | Unsafe scheduled commands | Review scheduled tasks and their execution context |
| Automated scripts | Untrusted or improperly protected scripts | Validate inputs and protect script directories |
| PIN authentication | Weak authentication controls | Apply rate limits and monitor repeated failures |
| Restricted shells | Incomplete access restrictions | Enforce permissions independently of the shell |

### My defensive investigation framework

For every security activity, I should be able to answer:

1. **Action:** What did I do?
2. **Weakness:** What system behaviour or permission made it possible?
3. **Evidence:** What records or traces could the activity leave?
4. **Detection:** How could an administrator identify it?
5. **Prevention:** What control could prevent or limit it?

This turns a practical exercise into a security-analysis exercise.

---

## 7. Learning outcomes

After completing this category, I developed practical familiarity with:

- Comparing files and identifying changes.
- Understanding SSH login behaviour.
- Recognising special Linux permissions.
- Understanding user identity and privileged execution.
- Investigating local network services.
- Reading scheduled-task configurations.
- Interpreting shell scripts.
- Understanding authentication weaknesses.
- Recognising the limitations of restricted shells.

## 8. Key takeaway

**A system's security depends not only on who can access its information, but also on which processes can execute, under whose authority, and under what conditions.**

Understanding system behaviour is essential to investigating vulnerabilities, administering Linux systems and building more secure software environments.

## 9. Official learning references

OverTheWire Bandit — official level pages:

- Level 17 → 18: https://overthewire.org/wargames/bandit/bandit18.html
- Level 18 → 19: https://overthewire.org/wargames/bandit/bandit19.html
- Level 19 → 20: https://overthewire.org/wargames/bandit/bandit20.html
- Level 20 → 21: https://overthewire.org/wargames/bandit/bandit21.html
- Level 21 → 22: https://overthewire.org/wargames/bandit/bandit22.html
- Level 22 → 23: https://overthewire.org/wargames/bandit/bandit23.html
- Level 23 → 24: https://overthewire.org/wargames/bandit/bandit24.html
- Level 24 → 25: https://overthewire.org/wargames/bandit/bandit25.html
- Level 25 → 26: https://overthewire.org/wargames/bandit/bandit26.html
- Level 26 → 27: https://overthewire.org/wargames/bandit/bandit27.html

**Wargame:** https://overthewire.org/wargames/bandit/
