---
layout: default
title: Character Classes
parent: Regex
nav_order: 2
permalink: /regex/character-classes/
---

# Character Classes

Difficulty: Beginner

## Objective

Match a single character from a defined set using square brackets.

## Pattern

`^[A-Za-z0-9_]+$`

## Valid examples

- `user_123`
- `Alice`
- `42`
- `_`

## Invalid examples

- `user-name` — the hyphen is not in the class
- `hello world` — the space is not in the class
- `@home` — `@` is not in the class
- `café` — `é` is not in `A-Z` or `a-z`

## Explanation

| Pattern | Meaning |
|---|---|
| `^` | Start of the string |
| `[...]` | Character class: match exactly one character from the set |
| `A-Z` | Any uppercase ASCII letter |
| `a-z` | Any lowercase ASCII letter |
| `0-9` | Any digit |
| `_` | Literal underscore |
| `+` | One or more of the previous class |
| `$` | End of the string |

## Shorthands and negation

| Pattern | Meaning |
|---|---|
| `[^abc]` | Any character except `a`, `b` or `c` |
| `\d` | Any digit, same as `[0-9]` |
| `\D` | Any non-digit |
| `\w` | Any word character: `[A-Za-z0-9_]` |
| `\W` | Any non-word character |
| `\s` | Any whitespace character: space, tab, newline |
| `\S` | Any non-whitespace character |
| `.` | Any character except a newline |

Inside a character class, a literal `-` goes at the start or end of the class (`[a-z-]`), and `]` must be escaped (`\]`).

## Related concepts

- [Regex Basics]({{ '/regex/basics/' | relative_url }})
- [Quantifiers]({{ '/regex/quantifiers/' | relative_url }})
- [Email Validation]({{ '/regex/email-validation/' | relative_url }})
