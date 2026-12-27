---
layout: default
title: htmlspecialchars
parent: Regex
nav_order: 8
permalink: /regex/htmlspecialchars/
---

# htmlspecialchars

Difficulty: Beginner

## Objective

Convert HTML special characters into HTML entities so that user input is displayed as plain text instead of being interpreted as HTML by the browser. This is the standard way to prevent cross-site scripting (XSS) when outputting data in an HTML page.

## Syntax

```php
htmlspecialchars(
    string $string,
    int $flags = ENT_QUOTES | ENT_SUBSTITUTE | ENT_HTML401,
    ?string $encoding = null,
    bool $double_encode = true
): string
```

## Example

```php
<?php
$input = '<script>alert("XSS")</script>';

echo htmlspecialchars($input, ENT_QUOTES, 'UTF-8');
// Output: &lt;script&gt;alert(&quot;XSS&quot;)&lt;/script&gt;
```

Used inside a page:

```php
<p>Comment: <?= htmlspecialchars($comment, ENT_QUOTES, 'UTF-8') ?></p>
```

The browser displays the literal text `<script>alert("XSS")</script>` and never executes it as a script.

## Characters escaped

| Character | Becomes | Why it matters |
|---|---|---|
| `&` | `&amp;` | Starts an HTML entity |
| `<` | `&lt;` | Opens an HTML tag |
| `>` | `&gt;` | Closes an HTML tag |
| `"` | `&quot;` | Ends a double-quoted attribute |
| `'` | `&#039;` | Ends a single-quoted attribute (when `ENT_QUOTES` is set) |

## Use cases

- Displaying a username, comment or profile field that may contain `<`, `>`, `&` or quotes.
- Inserting untrusted values into HTML attributes: `<input value="<?= htmlspecialchars($value, ENT_QUOTES, 'UTF-8') ?>">`.
- Showing code snippets or error messages without breaking the page layout.
- Preventing reflected and stored XSS when data is written into HTML.

## Explanation

| Option | Meaning |
|---|---|
| `ENT_QUOTES` | Escape both double and single quotes |
| `ENT_SUBSTITUTE` | Replace invalid UTF-8 sequences instead of returning an empty string |
| `'UTF-8'` | Character encoding used for the input |
| `$double_encode = false` | Do not re-escape characters that are already HTML entities |

## Validation vs. escaping

Regex validation and `htmlspecialchars()` solve two different problems and work well together:

- **Validation** (for example [Email Validation]({{ '/regex/email-validation/' | relative_url }})) checks that the input has the expected format before you store it.
- **Escaping** with `htmlspecialchars()` makes a value safe to render in HTML, even if it contains characters such as `<`, `>` or quotes.

## Important notes

- `htmlspecialchars()` is an output-escaping function, not a validator. Validate input separately with regex or explicit rules.
- It does not protect SQL queries — use prepared statements for that.
- Escaping depends on context: inside `<script>`, a URL or CSS, use the escaping rules of that context instead.
- Use `ENT_QUOTES` so values are also safe inside single-quoted HTML attributes.
- `htmlspecialchars_decode()` reverses the conversion, while `htmlentities()` escapes every character that has an HTML entity.

## Related concepts

- [Email Validation]({{ '/regex/email-validation/' | relative_url }})
- [URL Validation]({{ '/regex/url-validation/' | relative_url }})
- [Regex Basics]({{ '/regex/basics/' | relative_url }})
- [XSS (Cross-Site Scripting)]({{ '/exploits/xss/' | relative_url }}) — how XSS is exploited and defended against with `str_replace()` and `htmlspecialchars()`
