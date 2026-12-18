---
layout: default
title: IPv4 Address
parent: Use Cases
nav_order: 2
permalink: /usecases/ip-address/
---

# IPv4 Address Validation in Practice

Difficulty: Intermediate

## Scenario

An administrator types a server IP address into a configuration form, or a script reads addresses from a log file.

## Objective

Accept only well-formed IPv4 addresses where every octet is between 0 and 255.

## Pattern

`^(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}$`

See [IPv4 Address]({{ '/regex/ip-address/' | relative_url }}) for the full explanation of the pattern.

## Example (Python)

```python
import re

IPV4_PATTERN = re.compile(
    r"^(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)"
    r"(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}$"
)

def is_valid_ipv4(value: str) -> bool:
    return IPV4_PATTERN.fullmatch(value.strip()) is not None

is_valid_ipv4("192.168.1.1")   # True
is_valid_ipv4("256.100.50.1")  # False
```

## Example (JavaScript)

```js
const ipv4Pattern = /^(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}$/;

function isValidIPv4(value) {
  return ipv4Pattern.test(value.trim());
}

isValidIPv4("10.0.0.1");      // true
isValidIPv4("192.168.1.1.1"); // false
```

## Valid examples

- `192.168.1.1`
- `10.0.0.1`
- `0.0.0.0`
- `255.255.255.255`

## Invalid examples

- `256.100.50.1` — 256 is greater than 255
- `192.168.1` — only three octets
- `192.168.01.1` — leading zeros are rejected
- `192.168.1.1.1` — five octets

## Good practices

- The regex checks the format. It does not check whether the address is reachable or routable.
- Reject leading zeros (`192.168.01.1`) because some tools interpret them as octal numbers.
- This pattern covers IPv4 only. Use a library or a parser when you also need IPv6.
- Standard libraries such as `ipaddress.ip_address()` in Python or `inet_pton()` in C validate addresses at the binary level.

## Related concepts

- [IPv4 Address (regex lesson)]({{ '/regex/ip-address/' | relative_url }})
- [Character Classes]({{ '/regex/character-classes/' | relative_url }})
- [Groups and Captures]({{ '/regex/groups/' | relative_url }})
