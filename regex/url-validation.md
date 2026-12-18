---
layout: default
title: URL Validation
parent: Regex
nav_order: 7
permalink: /regex/url-validation/
---

# URL Validation

Difficulty: Intermediate

## Objective

Validate a basic HTTP or HTTPS URL using regex.

## Pattern

`^https?://[A-Za-z0-9.-]+\.[A-Za-z]{2,}(?::\d{1,5})?(?:/[^\s]*)?$`

## Valid examples

- `https://example.com`
- `http://example.com/path?page=2`
- `https://sub.example.co.uk:8080/docs/intro`

## Invalid examples

- `example.com` — the scheme is missing
- `ftp://example.com` — only `http` and `https` are allowed
- `https://example` — the top-level domain is missing
- `https://exa mple.com` — spaces are not allowed

## Explanation

| Pattern | Meaning |
|---|---|
| `^` | Start of the string |
| `https?` | `http` followed by an optional `s` |
| `://` | Literal scheme separator |
| `[A-Za-z0-9.-]+` | Domain name: letters, digits, dots and hyphens |
| `\.` | Literal dot before the top-level domain |
| `[A-Za-z]{2,}` | Top-level domain: at least two letters |
| `(?::\d{1,5})?` | Optional port: a colon followed by 1 to 5 digits |
| `(?:/[^\s]*)?` | Optional path, query or fragment containing no whitespace |
| `$` | End of the string |

## Good to know

- This pattern checks the general shape of a URL. Use your language's URL parser as well to validate the host, the port range (0 to 65535) and the path.
- The pattern only accepts the `http` and `https` schemes, which is usually what you want for user-submitted links.

## Related concepts

- [Groups and Captures]({{ '/regex/groups/' | relative_url }})
- [Quantifiers]({{ '/regex/quantifiers/' | relative_url }})
- [Character Classes]({{ '/regex/character-classes/' | relative_url }})
- [URL Validation in practice]({{ '/usecases/url-validation/' | relative_url }})
