---
author: Arihant Bedagkar
title: knuth–morris–pratt
created on: 19-09-2023, 12:23 AM
tags:
  - kmp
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

The **KMP Algorithm** cleverly uses the previous comparison data. It can search for a pattern in $O(n)$ time as it never re-compares a text symbol that has matched a pattern symbol. However, it uses a partial match table to analyze the pattern structure. Construction of a partial match table takes $O(m)$ time.

### The Partial Match Table

Here’s the partial match table for the pattern *abababca*:

| char  | a   | b   | a   | b   | a   | b   | c   | a   |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- |
| index | 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   |
| value | 0   | 0   | 1   | 2   | 3   | 4   | 0   | 1   |

If we are looking at the eighth and last cell in the table, we are interested in the entire pattern, *abababca*. If we are looking at the seventh cell in the table, we are only interested in the first seven characters in the pattern, *abababc*. This just tells us about what each cell is referring to and not what it means yet.

Now, in order to talk about the meaning, we need to know about *proper prefixes* and *proper suffixes*.

**Proper Prefix:** All the characters in a string, with one or more cut off the end. *a*, *ab*, *aba*, *abab*, *ababa*, *ababab*, and *abababc* are all the proper prefixes of *abababca*.

**Proper Suffix:** All the characters in a string, with one or more cut off the beginning. *bababca*, *ababca*, *babca*, *abca*, *bca*, *ca*, *a* are all proper suffixes of *abababca*.

Hence, the value row in the partial match table mean,

>*The length of the longest proper prefix in the (sub)pattern that matches a proper suffix in the same (sub)pattern.*

Say we’re looking in the third cell. This means we’re only interested in the first three characters *aba*. In *aba*, there are two proper prefixes (*a* and *ab*) and two proper suffixes (*a* and *ba*). The proper prefix *ab* does not match either of the two proper suffixes. However, the proper prefix *a* matches the proper suffix *a*. Thus, the length of the longest proper prefix that matches a proper suffix, in this case, is $1$.

Let’s try it for the fourth cell. Here, we’re interested in the first four characters *abab*. We have three proper prefixes (*a*, *ab*, and *aba*) and three proper suffixes (*b*, *ab*, and *bab*). This time, *ab* is in both, and is two characters long, so cell four gets value $2$.

Just because it’s an interesting example, let’s also try it for cell five, which concerns *ababa*. We have four proper prefixes (*a*, *ab*, *aba*, and *abab*) and four proper suffixes (*a*, *ba*, *aba*, and *baba*). Now, we have two matches: *a* and *aba* are both proper prefixes and proper suffixes. Since *aba* is longer than *a*, it wins, and cell five gets value $3$.

Let’s skip ahead to cell seven (the second-to-last cell), which is concerned with the pattern *abababc*. Even without enumerating all the proper prefixes and suffixes, it should be obvious that there aren’t going to be any matches; all the suffixes will end with the letter *c*, and none of the prefixes will. Since there are no matches, cell seven gets $0$.

Finally, let’s look at cell eight, which is concerned with the entire pattern (*abababca*). Since they both start and end with *a*, we know the value will be at least $1$. However, that’s where it ends; at lengths two and up, all the suffixes contain a c, while only the last prefix (*abababc*) does. This seven-character prefix does not match the seven-character suffix (*bababca*), so cell eight gets $1$.

### How to Use the Partial Match Table

**Build the Partial Match Table:**
The only proper prefix of a string of length $1$ is the empty string whose length is $0$. If we know the partial match of first $k$ characters and would want to know the partial match of first $k+1$ characters, then we compare the $(k+1)^{th}$ character with the character just after the partial match.

There are three cases:
- $pattern[i]=pattern[j]$: We can extend, we increment $j$ (which is also the length), we put it in `partial_match_table[i]` and we increment $i$ to move to the next character in pattern.
- $pattern[i]\ne pattern[j]$ and $j>0$: We take $j$ to the length of the partial match of the part that matched, which is the part that ends at $j-1$. The length of the partial match is `partial_match_table[j - 1]`, this is why we take $j$ to `partial_match_table[j - 1]`.
- $pattern[i]\ne pattern[j]$ and $j=0$: We put $0$ in `partial_match_table[i]` and increment $i$ to move to the next character in pattern.

**Find the Pattern in Text:**
We try to apply the same logic when building the partial match table to find the pattern matches in the text.

There are three cases:
- $text[i]=pattern[j]$: We can extend, we increment both $i$ and $j$.
- $text[i]\ne pattern[j]$ and $j>0$: We take $j$ to the length of the partial match of the part that matched, which is the part that ends at $j-1$. The length of the partial match is `partial_match_table[j - 1]`, this is why we take $j$ to `partial_match_table[j - 1]`.
- $text[i]\ne pattern[j]$ and $j=0$: We don't update the partial match table and only increment $i$ to move to the next character in text.

When all the characters in the pattern match with some contiguous characters in text, then we add the starting index of the pattern in the text to our result array.

## Code

```python
def kmp(text: str, pattern: str) -> List[int]:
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

    # Building the partial match table
    partial_match_table: List[int] = [0] * m
    i: int = 1
    j: int = 0

    while i < m:
        # Case 1
        if pattern[i] == pattern[j]:
            j += 1
            partial_match_table[i] = j
            i += 1
        # Case 2
        elif j > 0:
            j = partial_match_table[j - 1]
        # Case 3
        else:
            partial_match_table[i] = 0
            i += 1

    i = j = 0

    while i < n:
        # Case 1
        if text[i] == pattern[j]:
            i += 1
            j += 1
        # Case 2
        elif j > 0:
            j = partial_match_table[j - 1]
        # Case 3
        else:
            i += 1

        # Entire pattern has been matched
        if j >= m:
            # Reset the pattern index
            j = 0

            # Add the starting index to result
            occurrences.append(i - m)

    return occurrences
```

## Complexity Analysis

- Time: $O(m+n)$
- Space: $O(m)$

## Applications

The KMP algorithm is primarily known for string matching or substring search, but it has a range of applications both direct and indirect. Here's a list of some of its possible applications:

1. **Basic String Matching:** Find occurrences of a substring (pattern) in a given string (text).
2. **Search Engines:** Used in search engines to find matches of search queries within larger texts.
3. **Text Editor Utilities:** Implementing 'find' or 'search' functions in text editors or Integrated Development Environments (IDEs).
4. **Virus Scanning:** Searching for known virus signatures in files.
5. **DNA Sequence Analysis:** In bioinformatics, for finding patterns in DNA sequences.
6. **Plagiarism Detection:** Searching for portions of text in a larger corpus to detect copied material.
7. **Data Compression:** Some data compression algorithms, like Ziv-Lempel, rely on finding repeated substrings.
8. **Network Packet Analysis:** Looking for signatures or patterns in network data.
9. **File Integrity and Difference Checkers:** Tools like 'diff' in Unix might employ string matching algorithms to find differences or similarities between files.
10. **Autocomplete Features:** Applications that require predicting the next sequence of characters based on a prefix can utilize the KMP algorithm.
11. **Natural Language Processing (NLP):** Finding patterns or sequences in large text corpora.
12. **Renaming Utilities:** Batch renaming tools that search for specific patterns in filenames.
13. **Digital Forensics:** Searching for specific patterns or signatures in large datasets.
14. **Refactoring Code:** In software engineering, finding and replacing instances of a particular code structure or method.
15. **Music Matching:** Finding a sequence of notes within a larger musical piece.
16. **Building Other Algorithms:** The KMP failure function (or the partial match table) is itself used in other string processing algorithms.

These are just a few applications of the KMP algorithm. Its efficiency in string matching ensures its relevance in any domain where quick and efficient pattern searching is required.