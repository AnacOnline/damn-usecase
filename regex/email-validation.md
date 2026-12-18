---
layout: default
title: Email Validation
parent: Regex
nav_order: 5
permalink: /regex/email-validation/
---

# Email Validation

Difficulty: Beginner

## Objective

Validate a basic email address using regex.

## Pattern

`^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$`

## Valid examples

- user@gmail.com
- john.doe@example.org

## Invalid examples

- user@
- @gmail.com
- user@gmail

## Explanation

| Pattern | Meaning |
|---|---|
| `^` | Start of the string |
| `[A-Za-z0-9._%+-]+` | Local part: one or more letters, digits, `.`, `_`, `%`, `+` or `-` |
| `@` | At symbol |
| `[A-Za-z0-9.-]+` | Domain name: letters, digits, dots or hyphens |
| `\.` | Literal dot before the top-level domain |
| `[A-Za-z]{2,}` | Top-level domain: at least two letters |
| `$` | End of the string |

## Related concepts

- [Character Classes]({{ '/regex/character-classes/' | relative_url }})
- [Quantifiers]({{ '/regex/quantifiers/' | relative_url }})
- [Regex Basics]({{ '/regex/basics/' | relative_url }})
- [Email Validation in practice]({{ '/usecases/email-validation/' | relative_url }})
