---
layout: default
title: IPv4 Address
parent: Regex
nav_order: 6
permalink: /regex/ip-address/
---

# IPv4 Address

Difficulty: Intermediate

## Objective

Validate an IPv4 address in dotted-quad notation, where each of the four octets is a number from 0 to 255.

## Pattern

`^(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}$`

## Valid examples

- `192.168.1.1`
- `10.0.0.1`
- `0.0.0.0`
- `255.255.255.255`

## Invalid examples

- `256.100.50.1` — 256 is greater than 255
- `192.168.1` — only three octets
- `192.168.1.1.1` — five octets
- `192.168.01.1` — leading zeros are not allowed
- `192.168.1.-1` — negative numbers are not allowed

## Explanation

| Pattern | Meaning |
|---|---|
| `^` / `$` | Start / end of the string |
| `25[0-5]` | 250 to 255 |
| `2[0-4]\d` | 200 to 249 |
| `1\d\d` | 100 to 199 |
| `[1-9]?\d` | 0 to 99: an optional digit from 1 to 9, followed by any digit |
| `(...)` | One octet: one of the four ranges above |
| `\.` | Literal dot |
| `(\. ...){3}` | Repeat the dot-plus-octet group exactly three more times |

The order of the alternatives matters: longer ranges such as `250` to `255` are tried before shorter ones, so `255` is not split into `25` and `5`.

## Related concepts

- [Character Classes]({{ '/regex/character-classes/' | relative_url }})
- [Groups and Captures]({{ '/regex/groups/' | relative_url }})
- [Quantifiers]({{ '/regex/quantifiers/' | relative_url }})
- [IPv4 Address Validation in practice]({{ '/usecases/ip-address/' | relative_url }})
