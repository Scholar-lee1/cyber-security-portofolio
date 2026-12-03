# CATEGORY 03: TEXT PROCESSING, SEARCHING & DATA INTERPRETATION

**Levels:** Bandit 7–11 (Levels 7 → 8 through 11 → 12)

### 1. Introduction & Objective

After learning how to locate files through their properties, the next step was understanding how to examine their contents efficiently.

The objective of this category was to develop familiarity with command-line text processing, pattern matching, filtering, extracting readable information, and interpreting encoded data.

### 2. The Journey: Making Sense of the Information

Imagine that after exploring a large records facility, you finally locate the documents you need. However, the information is spread across thousands of entries, some repeated several times, while other files contain information that cannot be understood simply by opening them.

Reading everything manually would be inefficient.

You need ways to search for specific information, separate useful records from unnecessary ones, and understand how information is represented.

That was the next stage of my journey through Bandit. I began working with larger collections of text, identifying unique entries, extracting readable information from non-text files, and decoding encoded content.

The focus shifted from finding information to interpreting it.

| Level Transition | Challenge / Learning Focus |
|---|---|
| 7 → 8 | Searching a large text file to locate information appearing next to a specific keyword (`millionth`). |
| 8 → 9 | Identifying the only line that occurs once in a file containing repeated entries. |
| 9 → 10 | Extracting human-readable strings from a file containing non-text data. |
| 10 → 11 | Decoding information stored in Base64 format. |
| 11 → 12 | Reversing a ROT13 letter transformation using character translation. |

### 4. Concepts Learned

- Text searching and pattern matching.
- Sorting and identifying unique records.
- Extracting readable strings from non-text files.
- Data encoding and decoding.
- Character substitution and ROT13.
- Command chaining through pipelines.
- Standard input and output.

### 5. Commands & Their Functions

| Command / Operator | Function |
|---|---|
| `grep` | Searches text for matching patterns. |
| `sort` | Sorts lines of text into a specified order. |
| `uniq` | Identifies or filters repeated adjacent lines. |
| `uniq -u` | Displays lines that occur only once. |
| `strings` | Extracts sequences of printable characters from binary files. |
| `base64` | Encodes or decodes data using Base64. |
| `base64 -d` | Decodes Base64-encoded data. |
| `tr` | Translates or replaces characters in input. |
| `cat` | Displays file contents and can pass them into another command. |
| `file` | Identifies the type of a file. |
| `\|` | Passes the output of one command as input to another. |

**Important command examples:**

```bash
grep "millionth" data.txt

sort data.txt | uniq -u

strings data.txt | grep "==="

base64 -d data.txt

tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt
```

**Technical notes:**

- `uniq` normally compares adjacent lines, which is why sorting first is important when identifying duplicates across an entire file.
- `strings` extracts readable character sequences; it does not convert an entire binary file into ordinary text.
- Base64 is an encoding scheme, not encryption. It does not provide confidentiality.
- ROT13 shifts letters by 13 positions. The `tr` command performs the character substitution.

### 6. Security Practice

Practised searching through text-based information, isolating unique records, extracting readable content from non-text data, and interpreting encoded information.

These techniques are also relevant to examining logs, reviewing system output, and understanding how information may be stored or exposed.

### 7. Outcome

Successfully completed five level transitions, gaining practical familiarity with text searching, data filtering, unique-entry identification, readable-string extraction, Base64 decoding, and character transformation.

### 8. Key Takeaway

Information is not always presented in a form that is immediately useful or understandable.

Command-line utilities allow us to search, filter, organise, extract, and interpret information efficiently. Understanding encoding is equally important because encoded information is not necessarily protected information.

### 9. Defensive Security Perspective

**Potential weakness:** Sensitive information exposed in logs, files, application output, or encoded data that is mistakenly treated as protected.

**Possible evidence:** Unusual text entries, exposed credentials, repeated records, readable strings within files, and suspicious data transformations.

**Detection:** Examine logs, search for sensitive information, and investigate unusual access or data-processing activity.

**Prevention:** Restrict access to sensitive information, use appropriate encryption for confidentiality, and establish proper logging and data-handling practices.

### 10. Lab Reference

The exercises were completed using the official OverTheWire Bandit environment.

Official resource: https://overthewire.org/wargames/bandit/
