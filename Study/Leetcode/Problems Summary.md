---
author: Arihant Bedagkar
title: Problems Summary
created on: 07-09-2023, 05:15 PM
---

Create a data view for the list of problems based on difficulty, tags, etc.

```dataview
table without id link(file.name, join(map(split(title, "-"), (x) => upper(substring(x, 0, 1)) + substring(x, 1)), " ")) as Title, upper(substring(difficulty, 0, 1)) + substring(difficulty, 1) as Difficulty, tags as Tags from "Study/Leetcode/Leetcode Solutions"
```
