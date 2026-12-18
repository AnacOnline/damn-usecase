---
layout: default
title: Quantifiers
parent: Regex
nav_order: 3
permalink: /regex/quantifiers/
---

# Quantifiers

Difficulty: Beginner

## Objective

Control how many times the previous character or group must repeat.

## Pattern

`^\d{3}-\d{3}-\d{4}$`

## Valid examples

- `555-123-4567`
- `000-000-0000`

## Invalid examples

- `555-12-4567` — the middle group has only two digits
- `5551234567` — the hyphens are missing
- `555-1234-567` — the groups are in the wrong positions
- `555-123-45678` — the last group has five digits

## Explanation

| Pattern | Meaning |
|---|---|
| `^` | Start of the string |
| `\d` | Any digit |
| `{3}` | Exactly three of the previous element |
| `-` | Literal hyphen |
| `{4}` | Exactly four of the previous element |
| `$` | End of the string |

## Quantifier reference

| Quantifier | Meaning | Example |
|---|---|---|
| `*` | Zero or more | `ab*` matches `a`, `ab`, `abb` |
| `+` | One or more | `ab+` matches `ab`, `abb` |
| `?` | Zero or one (optional) | `colou?r` matches `color`, `colour` |
| `{n}` | Exactly `n` times | `a{3}` matches `aaa` |
| `{n,}` | At least `n` times | `a{2,}` matches `aa`, `aaa` |
| `{n,m}` | Between `n` and `m` times | `a{2,4}` matches `aa`, `aaa`, `aaaa` |

Greedy quantifiers (`*`, `+`, `{n,m}`) match as many characters as possible. Adding `?` makes them lazy (`*?`, `+?`, `{n,m}?`) so they match as few as possible.

## Related concepts

- [Regex Basics]({{ '/regex/basics/' | relative_url }})
- [Character Classes]({{ '/regex/character-classes/' | relative_url }})
- [Groups and Captures]({{ '/regex/groups/' | relative_url }})
