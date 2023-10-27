---
author: Arihant Bedagkar
title: rabin-karp
created on: 19-09-2023, 12:23 AM
tags:
  - rabin_karp
  - pattern_searching
  - string
---
## Problem Statement

Given two strings $text$ and $pattern$. Find the indices of all the occurrences of $pattern$ in $text$.

**Input:**
$text=aaaabcaaabcba$
$pattern=aabc$

**Output:** $[2,7]$

**Explanation:** The $pattern$ occurs twice in the $text$, starting from index $2$ and $7$:
- aa<u>aabc</u>aaabcba
- aaaabca<u>aabc</u>ba

## Introduction

The naive algorithm for pattern matching runs in $O(n*m)$ time, where $n$ is the length of the text and $m$ is the length of the pattern. This is because the algorithm doesn’t remember any information about the past matched characters. It basically matches a character with a different pattern character over and over again.

The **Rabin-Karp Algorithm** is a string matching algorithm that uses hashing to search for a pattern within a text. It works by calculating the hash value of the pattern and then sliding the pattern over the text, recalculating the hash at each position. When the hash of the current text window matches the hash of the pattern, a full string comparison is performed to confirm the match.
Rabin-Karp is a specific application of a **Rolling Hash Algorithm**.

### The Rolling Hash Algorithm

- The Rolling Hash is a more general concept used for a variety of purposes beyond just string matching.
- It is used to efficiently update the hash value of a sliding window as it moves across a larger dataset, such as a text or an array, without recalculating the entire hash each time.
- Rolling hashes are useful for tasks like data deduplication, data chunking, and substring searching, but they don't necessarily involve pattern matching. The hash value is used as a fingerprint to identify data chunks.
- Various rolling hash functions, including Rabin-Karp, can be applied to different types of data.

## Code

```python
def rabin_karp(text: str, pattern: str) -> List[int]:
    n: int = len(text)
    m: int = len(pattern)

    # Finding the pattern in text
    occurrences: List[int] = []

    # If pattern is empty
    if not pattern:
        return [0]

    # If text is empty or the length of pattern is greater than the length of text
    if not text or m >= n:
        return [0] if text == pattern else []

    # Define a prime number for the hash calculation
    # Any prime number works
    prime: int = 101

    # Calculate the hash of the pattern
    pattern_hash: int = 0
    text_hash: int = 0

    # Typically used for ASCII characters
    base: int = 256

    for i in range(m):
        pattern_hash: int = (pattern_hash * base + ord(pattern[i])) % prime
        text_hash: int = (text_hash * base + ord(text[i])) % prime

    for i in range(n - m + 1):
        # If the hash values match, perform a full string comparison
        if pattern_hash == text_hash:
            if text[i:i + m] == pattern:
                occurrences.append(i)

        # Update the rolling hash for the next window
        if i < n - m:
            # Remove the leftmost character's contribution
            leftmost_char_value: int = ord(text[i])
            text_hash: int = (text_hash - (leftmost_char_value * (base ** (m - 1)))) % prime

            # Add the new character's contribution
            rightmost_char_value: int = ord(text[i + m])
            text_hash: int = (text_hash * base + rightmost_char_value) % prime

    return occurrences
```

## Complexity Analysis

- Time: $O(m*n)$
- Space: $O(1)$

## Applications

The Rabin-Karp algorithm is a versatile string matching algorithm with various applications, including:
1. **Text Search:** Rabin-Karp is commonly used to search for a pattern within a larger body of text. It efficiently identifies all occurrences of a pattern in a text.
2. **Plagiarism Detection:** It's used in plagiarism detection systems to find similarities between documents by identifying identical or near-identical sections of text.
3. **Data Deduplication:** Rabin-Karp can be used to find duplicate data chunks within a dataset. It's employed in storage systems to eliminate redundant data.
4. **Spell Checking:** It's used in spell-checking algorithms to identify potentially misspelled words by searching for similar words in a dictionary.
5. **String Comparison:** Rabin-Karp can be used for comparing strings or documents to determine their similarity or dissimilarity.
6. **Biological Sequence Matching:** In bioinformatics, Rabin-Karp is used for searching and matching sequences of DNA, RNA, or proteins.
7. **Content-based File Retrieval:** It's used in content-based file retrieval systems to find similar documents or images within a database.
8. **Data Chunking and Compression:** In data compression algorithms like content-defined chunking, Rabin-Karp helps identify chunks of data for efficient compression and decompression.
9. **Network Intrusion Detection:** Rabin-Karp is applied in network security to identify patterns of malicious activities or attacks in network traffic.
10. **Spam Email Filtering:** It's used in spam filters to detect spam emails by searching for known patterns or characteristics in email content.
11. **Pattern Matching in Compilers:** In compilers, Rabin-Karp can be used for pattern matching in source code, aiding in lexical analysis and parsing.
12. **Video and Audio Processing:** It can be applied in video and audio processing to detect similar audio or video segments in large datasets.
13. **Fingerprint Identification:** Rabin-Karp is used in fingerprint identification systems to match and identify fingerprints by comparing them with a database of known prints.
14. **Natural Language Processing:** In NLP applications, it can help identify similar phrases, sentences, or text passages.
15. **Cross-referencing and Indexing:** It's used for cross-referencing and indexing purposes, such as in document retrieval systems.

These applications highlight the flexibility and utility of the Rabin-Karp algorithm in various domains, particularly when you need to efficiently search for patterns or similarities in data.