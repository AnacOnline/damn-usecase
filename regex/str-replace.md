---
layout: default
title: str_replace
parent: Regex
nav_order: 9
permalink: /regex/str-replace/
---

# str_replace

Difficulty: Beginner

## Objective

Replace every occurrence of a literal substring in a string, without using a regular expression. `str_replace()` is the right tool for simple text substitution. Regex validation and `str_replace()` are often used together: validate the input first, then normalize or redact it with literal replacements.

## Syntax

```php
str_replace(
    array|string $search,
    array|string $replace,
    string|array $subject,
    int &$count = null
): string|array
```

## Example

```php
<?php
$text = 'Contact: admin@example.com';

echo str_replace('admin@example.com', 'support@example.com', $text);
// Contact: support@example.com
```

Several replacements at once:

```php
<?php
$text = 'Hello, World!';

$result = str_replace(
    ['Hello', 'World'],
    ['Bonjour', 'monde'],
    $text
);

echo $result; // Bonjour, monde!
```

Counting replacements:

```php
<?php
$count = 0;

echo str_replace('a', 'A', 'banana', $count); // bAnAnA
echo $count; // 3
```

## How it works

| Parameter | Meaning |
|---|---|
| `$search` | Literal string or array of strings to find. This is not a regex. |
| `$replace` | Replacement string or array of replacement strings. |
| `$subject` | String or array to process. |
| `&$count` | Filled with the number of replacements performed. |

- The search is **case-sensitive**. Use `str_ireplace()` when case must be ignored.
- Every occurrence is replaced, not just the first one.
- Arrays are processed in order, and later pairs see the result of earlier ones:

```php
<?php
echo str_replace(['a', 'b'], ['b', 'c'], 'a'); // c
```

- If `$subject` is an array, the function returns an array.
- `str_replace()` works on bytes, not Unicode characters. It is not multibyte-aware.

## Use cases

- Replacing placeholders in templates, for example `[name]` or `:name`.
- Normalizing user input before validation: removing spaces, dashes or dots from a phone number.
- Cleaning imported data: normalizing line endings or removing a byte-order mark.
- Renaming file extensions or building simple slugs.
- Redacting secrets before writing a log line.
- Replacing a word or phrase in user-facing text.

## Security use cases

`str_replace()` can tighten security when it is used for **normalization** or **defense in depth**, not as the only protection.

### Remove line breaks to prevent header and log injection

```php
<?php
$safe = str_replace(["\r", "\n"], '', $value);
```

A carriage return or line feed inside a value passed to an email header, a redirect or a log file can create a new header or a forged log entry. Validate the value first, and prefer a mail library that handles headers safely.

### Strip null bytes

```php
<?php
$safe = str_replace("\0", '', $input);
```

Historically, a null byte could truncate a string in filesystem APIs. Modern PHP rejects null bytes in many functions, but removing them is still a cheap defense-in-depth measure before a value reaches a path, a database or an external command.

### Redact secrets before logging

```php
<?php
$line = str_replace($apiKey, '[REDACTED]', $line);
```

Replace the longest secrets first so a shorter secret does not partially rewrite a longer one. Redaction is not a substitute for not logging sensitive data in the first place.

### Normalize input before validation

```php
<?php
$phone = str_replace([' ', '-', '.', '(', ')'], '', $phone);

if (!preg_match('/^\+?[0-9]{7,15}$/', $phone)) {
    // reject
}
```

Normalize with `str_replace()`, then validate with an allowlist pattern. Do not treat the replacement itself as validation.

### Remove invisible characters

```php
<?php
$clean = str_replace(
    ["\u{200B}", "\u{200C}", "\u{200D}", "\u{FEFF}"],
    '',
    $input
);
```

Zero-width characters can spoof usernames or slip past naive filters. `str_replace()` removes only the exact byte sequences listed; for full Unicode normalization use the `Normalizer` class.

### Clean up file names (defense in depth)

```php
<?php
$name = str_replace(['/', '\\', "\0", "\r", "\n"], '', $name);
$name = basename($name);
```

After this, still restrict the extension with an allowlist and prefer a generated file name. `str_replace()` alone does not make a path safe.

## Where str_replace is not enough

Replacement is not escaping. These patterns are common but unsafe:

| Attempt | Why it fails | Correct approach |
|---|---|---|
| `str_replace('<script>', '', $input)` | Bypassed by `<scr<script>ipt>alert(1)</script>` (the inner tag is removed, the outer text becomes a valid script tag), by `<img src=x onerror=alert(1)>`, by case variations, and by many other vectors | Escape at output with [htmlspecialchars]({{ '/regex/htmlspecialchars/' | relative_url }}) |
| `str_replace("'", "''", $input)` | Does not protect numeric contexts such as `1 OR 1=1`, and does not handle every database or charset | Prepared statements |
| `str_replace('../', '', $path)` | `....//` becomes `../` after one pass; URL encoding and absolute paths also bypass it | `basename()`, `realpath()`, base-directory check, allowlist |
| Removing shell metacharacters with `str_replace()` | Newlines, `$()` and backticks still execute in the shell | `escapeshellarg()` or `proc_open()` with an argument array |
| `str_replace('javascript:', '', $url)` | `JaVaScRiPt:`, `java` + tab + `script:` and HTML entities bypass the literal match | `filter_var()` plus an `http`/`https` scheme allowlist |
| `str_replace(['=', '+', '-', '@'], '', $csv)` | Corrupts legitimate data and does not cover every formula prefix | Prefix dangerous leading characters with `'` and quote fields, or encode the CSV properly |

### XSS: escaping is not replacement

```php
<?php
// Unsafe: a blocklist can always be bypassed.
$safe = str_replace('<script>', '', $input);

// Safe: escape the value for the HTML context where it is displayed.
echo htmlspecialchars($input, ENT_QUOTES, 'UTF-8');
```

`str_replace()` removes what you thought of. `htmlspecialchars()` neutralizes every character that could change the HTML structure, which is why it is the correct defense for HTML output.

### SQL injection: use prepared statements

```php
<?php
// Unsafe: does nothing when the value is used without quotes.
$name = str_replace("'", "''", $_GET['name']);
$sql = "SELECT * FROM users WHERE id = $name";

// Safe: the driver sends the value separately from the SQL text.
$stmt = $pdo->prepare('SELECT * FROM users WHERE name = ?');
$stmt->execute([$_GET['name']]);
```

### Path traversal: validate the final path

```php
<?php
// Unsafe: bypassed by ....// and other tricks.
$file = str_replace('../', '', $_GET['file']);

// Safer: keep only the base name, resolve the path and check the directory.
$base = realpath('/var/www/uploads');
$path = realpath($base . '/' . basename($_GET['file']));

if ($path === false || !str_starts_with($path, $base . DIRECTORY_SEPARATOR)) {
    // reject
}
```

## str_replace vs. preg_replace

| | `str_replace()` | `preg_replace()` |
|---|---|---|
| Search | Literal text | Regular expression |
| Speed | Fast for simple text | More overhead |
| Case sensitivity | Case-sensitive (`str_ireplace()` for the opposite) | `i` modifier |
| Unicode | Byte-based | `/u` modifier |
| Best for | Exact substitutions | Patterns, classes, boundaries |

- Use `str_replace()` for exact text.
- Use `preg_replace()` for patterns, for example collapsing whitespace: `preg_replace('/\s+/', ' ', $input)`.
- Never pass user input directly as a regex pattern. Use `preg_quote()` if a pattern must contain a user value.
- The `/e` modifier was removed in PHP 7. Do not use `eval()` to emulate it.

## Best practices

- Validate with an allowlist first, normalize with `str_replace()`, then escape at output for the target context.
- Do not use replacement as a sanitizer for HTML, SQL, shell commands, file paths or URLs.
- Remember that array replacements are sequential: an earlier replacement can create a match for a later one.
- Use the `$count` parameter to detect unexpected input.
- Keep the original value when possible and normalize a copy.
- Use the right tool for each context: `htmlspecialchars()` for HTML, prepared statements for SQL, `basename()` and `realpath()` for paths, `escapeshellarg()` for the shell.
- `str_replace()` is byte-based. For Unicode normalization, use `Normalizer` or `preg_replace()` with the `/u` modifier.
- Redact secrets before logging, and never log credentials or tokens.

## Security checklist

| Goal | Correct tool |
|---|---|
| Display untrusted text in HTML | `htmlspecialchars($value, ENT_QUOTES, 'UTF-8')` |
| Query a database | Prepared statements |
| Run an external command | `escapeshellarg()` or `proc_open()` with an array |
| Open a user-selected file | `basename()`, `realpath()` and an allowlist |
| Validate a URL | `filter_var()` plus an `http`/`https` allowlist |
| Prevent email header injection | Remove `\r` and `\n`, validate, use a mail library |
| Redact logs | Replace secrets with `[REDACTED]` before writing |
| Simple literal edits | `str_replace()` |

## Related concepts

- [htmlspecialchars]({{ '/regex/htmlspecialchars/' | relative_url }}) — escape values before displaying them in HTML.
- [Email Validation]({{ '/regex/email-validation/' | relative_url }}) — validate an email address before storing or using it.
- [URL Validation]({{ '/regex/url-validation/' | relative_url }}) — accept only safe HTTP and HTTPS links.
- [Regex Basics]({{ '/regex/basics/' | relative_url }}) — understand the patterns used for validation.
- [XSS (Cross-Site Scripting)]({{ '/exploits/xss/' | relative_url }}) — see why `str_replace()` alone does not stop XSS and how to combine it with `htmlspecialchars()`.
