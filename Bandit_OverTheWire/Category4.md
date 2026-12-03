# CATEGORY 04: DATA TRANSFORMATION & COMPRESSION

**Level:** Bandit 12 → 13

### 1. Introduction & Objective

The objective of this exercise was to understand how data can be transformed, compressed, and stored in different file formats, and how to reverse those transformations to retrieve the original information.

### 2. The Journey: Unpacking What Is Hidden

Imagine receiving a package that has been wrapped several times. Each layer must be identified and removed before you can access what is inside.

This was the nature of this Bandit challenge.

I encountered a file containing a hexadecimal representation of binary data. Rather than treating it as an ordinary text file, I had to reconstruct the original data, identify its actual file format, and progressively decompress it.

The process involved working with different compression and archive formats, requiring me to identify each format before choosing the appropriate extraction method.

### 3. Level-by-Level Progression

| Level Transition | Challenge / Learning Focus |
|---|---|
| 12 → 13 | Reconstructing binary data from a hexadecimal dump, identifying file formats, and repeatedly extracting or decompressing nested data until the original information is recovered. |

### 4. Concepts Learned

- Hexadecimal representation of binary data.
- Converting hexadecimal dumps back into binary files.
- File format identification.
- Data compression and decompression.
- Archive extraction.
- Handling nested compressed files.
- Understanding the differences between compression formats and archive formats.

### 5. Commands & Their Functions

| Command | Function |
|---|---|
| `xxd` | Creates hexadecimal dumps of files and can reconstruct binary data. |
| `xxd -r` | Reverses a hexadecimal dump into its original binary representation. |
| `file` | Identifies a file's format and type. |
| `gzip` | Compresses or decompresses files using gzip. |
| `bzip2` | Compresses or decompresses files using bzip2. |
| `tar` | Creates and extracts archive files. |
| `mkdir` | Creates directories. |
| `cp` | Copies files. |
| `mv` | Moves or renames files. |
| `rm` | Removes files. |

**Important command examples:**

```bash
xxd -r data.txt > data

file data

gzip -d filename.gz

bzip2 -d filename.bz2

tar -xf filename.tar
```

**Technical notes:**

- Hexadecimal is a base-16 representation commonly used to display binary data.
- Compression reduces the size of data, while archiving combines files into a single archive.
- Different formats require different tools for extraction.
- The `file` command helps identify the format instead of relying solely on a filename extension.

### 6. Security Practice

Practised examining unfamiliar file contents, reconstructing binary data, identifying file formats, and extracting information from nested compressed files.

### 7. Outcome

Successfully completed the level by reversing the hexadecimal representation and progressively identifying and extracting the different layers of compressed and archived data.

### 8. Key Takeaway

A file's extension or appearance does not always reveal its actual format. Understanding file signatures, binary representation, compression, and archiving makes it possible to inspect and process unfamiliar data.

### 9. Defensive Security Perspective

**Potential weakness:** Improper handling of compressed archives, including unexpected file contents, unsafe extraction locations, or insufficient validation of files.

**Possible evidence:** Unexpected file types, archive contents, unusual extraction activity, and files created during decompression.

**Detection:** Inspect unfamiliar files, validate archive contents, and monitor unexpected file creation or extraction activity.

**Prevention:** Validate files before processing, use trusted sources, restrict extraction permissions, and avoid blindly extracting untrusted archives.

### 10. Lab Reference

The exercise was completed using the official OverTheWire Bandit environment.

Official resource: https://overthewire.org/wargames/bandit/
