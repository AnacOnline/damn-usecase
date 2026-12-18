---
layout: default
title: URL Validation
parent: Use Cases
nav_order: 3
permalink: /usecases/url-validation/
---

# URL Validation in Practice

Difficulty: Intermediate

## Scenario

A form lets users submit a link: a profile website, an article source or a webhook endpoint. The application should only accept `http` and `https` URLs.

## Objective

Check the URL format with regex, then use a URL parser to validate the rest (host, port, path).

## Pattern

`^https?://[A-Za-z0-9.-]+\.[A-Za-z]{2,}(?::\d{1,5})?(?:/[^\s]*)?$`

See [URL Validation]({{ '/regex/url-validation/' | relative_url }}) for the full explanation of the pattern.

## Example (PHP)

```php
<?php
function isValidUrl(string $url): bool
{
    $url = trim($url);

    $pattern = '#^https?://[A-Za-z0-9.-]+\.[A-Za-z]{2,}(?::\d{1,5})?(?:/[^\s]*)?$#';
    if (preg_match($pattern, $url) !== 1) {
        return false;
    }

    return filter_var($url, FILTER_VALIDATE_URL) !== false;
}

isValidUrl('https://example.com/path?page=2'); // true
isValidUrl('ftp://example.com');               // false
```

## Example (JavaScript)

```js
const urlPattern = /^https?:\/\/[A-Za-z0-9.-]+\.[A-Za-z]{2,}(?::\d{1,5})?(?:\/[^\s]*)?$/;

function isValidUrl(value) {
  const url = value.trim();
  if (!urlPattern.test(url)) {
    return false;
  }

  try {
    const parsed = new URL(url);
    return parsed.protocol === "http:" || parsed.protocol === "https:";
  } catch {
    return false;
  }
}

isValidUrl("https://example.com/docs"); // true
isValidUrl("javascript:alert(1)");      // false
```

## Valid examples

- `https://example.com`
- `http://example.com/path?page=2`
- `https://sub.example.co.uk:8080/docs/intro`

## Invalid examples

- `example.com` — the scheme is missing
- `ftp://example.com` — only `http` and `https` are allowed
- `https://example` — the top-level domain is missing
- `https://exa mple.com` — spaces are not allowed

## Good practices

- Use the regex as a first filter, then parse the URL with your language's URL library (`new URL()` in JavaScript, `parse_url()` in PHP, `urllib.parse` in Python).
- Allowlist the schemes you support and reject dangerous ones such as `javascript:` or `data:`.
- Never fetch a user-supplied URL blindly on the server: it can lead to server-side request forgery (SSRF). Resolve the host and block private and internal address ranges first.
- The port part `\d{1,5}` accepts numbers above 65535; let the URL parser enforce the valid port range.
- The top-level domain check `[A-Za-z]{2,}` is a simplification. Convert internationalized domain names to punycode before validating them.

## Related concepts

- [URL Validation (regex lesson)]({{ '/regex/url-validation/' | relative_url }})
- [Groups and Captures]({{ '/regex/groups/' | relative_url }})
- [Character Classes]({{ '/regex/character-classes/' | relative_url }})
- [Email Validation]({{ '/usecases/email-validation/' | relative_url }})
