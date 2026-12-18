---
layout: default
title: Regex Basics
parent: Regex
nav_order: 1
permalink: /regex/basics/
---

# Regex Basics

Difficulty: Beginner

## Objective

Understand what a regular expression is and how to read a simple pattern.

A regular expression (regex) is a sequence of characters that describes a search pattern. It can check whether a string matches a pattern, extract parts of a string, or replace text inside it.

## Pattern

`^cat$`

## Valid examples

- `cat`

## Invalid examples

- `cats` — extra characters after the pattern
- `my cat` — extra characters before the pattern
- `Cat` — regex is case-sensitive by default

## Explanation

| Pattern | Meaning |
|---|---|
| `^` | Start of the string |
| `cat` | Literal characters: match `c`, then `a`, then `t` |
| `$` | End of the string |

Without the anchors, the pattern `cat` would also match inside `cats` or `my cat`.

## Common metacharacters

| Symbol | Meaning | Example |
|---|---|---|
| `.` | Any single character | `c.t` matches `cat`, `cot`, `c9t` |
| `*` | Zero or more of the previous element | `ab*` matches `a`, `ab`, `abb` |
| `+` | One or more of the previous element | `ab+` matches `ab`, `abb` |
| `?` | Zero or one of the previous element | `colou?r` matches `color`, `colour` |
| `^` / `$` | Start / end of the string | `^cat$` matches only `cat` |
| `[abc]` | Character class | `[bc]at` matches `bat`, `cat` |
| `(abc)` | Group | `(ab)+` matches `ab`, `abab` |
| `\` | Escape a metacharacter | `\.` matches a literal dot |
| `\|` | Alternation (or) | `cat\|dog` matches `cat` or `dog` |

## Related concepts

- [Character Classes]({{ '/regex/character-classes/' | relative_url }})
- [Quantifiers]({{ '/regex/quantifiers/' | relative_url }})
- [Groups and Captures]({{ '/regex/groups/' | relative_url }})
- [Email Validation]({{ '/regex/email-validation/' | relative_url }})
