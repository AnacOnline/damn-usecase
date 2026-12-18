---
layout: default
title: Groups and Captures
parent: Regex
nav_order: 4
permalink: /regex/groups/
---

# Groups and Captures

Difficulty: Beginner

## Objective

Group parts of a pattern and capture substrings so they can be extracted or reused.

## Pattern

`^(\d{4})-(\d{2})-(\d{2})$`

## Valid examples

- `2026-12-18` — captures `2026`, `12`, `18`
- `1999-01-01` — captures `1999`, `01`, `01`

## Invalid examples

- `18-12-2026` — the year comes first in this pattern
- `2026-1-1` — the month and the day need two digits each
- `2026/12/18` — slashes are not hyphens

## Explanation

| Pattern | Meaning |
|---|---|
| `^` / `$` | Start / end of the string |
| `(\d{4})` | Group 1: four digits (year) |
| `-` | Literal hyphen |
| `(\d{2})` | Group 2: two digits (month) |
| `(\d{2})` | Group 3: two digits (day) |

## Groups in practice

| Syntax | Name | Purpose |
|---|---|---|
| `( ... )` | Capturing group | Groups the pattern and remembers the matched text |
| `(?: ... )` | Non-capturing group | Groups without storing the match |
| `(?<name> ... )` | Named group | Capturing group with a readable name |
| `\1` | Backreference | Matches the same text as group 1 |

Extracting the parts of a date in JavaScript:

```js
const match = "2026-12-18".match(/^(\d{4})-(\d{2})-(\d{2})$/);
// match[1] => "2026", match[2] => "12", match[3] => "18"
```

The same pattern with a named group:

```js
const match = "2026-12-18".match(/^(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})$/);
// match.groups.year  => "2026"
// match.groups.month => "12"
// match.groups.day   => "18"
```

## Related concepts

- [Regex Basics]({{ '/regex/basics/' | relative_url }})
- [Quantifiers]({{ '/regex/quantifiers/' | relative_url }})
- [Character Classes]({{ '/regex/character-classes/' | relative_url }})
