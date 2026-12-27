---
layout: default
title: htmlspecialchars
parent: Use Cases
nav_order: 4
permalink: /usecases/htmlspecialchars/
---

# htmlspecialchars in Practice

Difficulty: Beginner

## Scenario

A comment form stores user messages and displays them back on the page. A visitor submits:

```html
<script>alert("XSS")</script>
```

If the page echoes that text directly, the browser runs the script. Escaping the value with `htmlspecialchars()` before writing it into HTML makes the browser display the characters as text instead.

## Objective

Render untrusted text in an HTML page safely by converting special characters to HTML entities.

## Reference

See [htmlspecialchars]({{ '/regex/htmlspecialchars/' | relative_url }}) in the Regex section for the full explanation of the function and its options.

## Example (PHP)

```php
<?php
$comment = '<script>alert("XSS")</script>';

// Safe: the browser displays the literal text instead of executing it.
echo '<p>' . htmlspecialchars($comment, ENT_QUOTES, 'UTF-8') . '</p>';
```

Output in the HTML source:

```html
<p>&lt;script&gt;alert(&quot;XSS&quot;)&lt;/script&gt;</p>
```

Inside an attribute:

```php
<input type="text" name="username" value="<?= htmlspecialchars($username, ENT_QUOTES, 'UTF-8') ?>">
```

## Unsafe vs. safe

| Input | Unsafe output | Escaped output |
|---|---|---|
| `<b>Hello</b>` | Browser shows **Hello** in bold | Browser shows the literal text `<b>Hello</b>` |
| `<script>alert(1)</script>` | Script executes | Text is displayed, no execution |
| `" onmouseover="alert(1)` | Breaks out of a quoted attribute | Attribute stays intact |

## Good practices

- Escape at output, not at input: store the original text and call `htmlspecialchars()` every time you write it into HTML.
- Always pass `ENT_QUOTES` and the correct encoding (`'UTF-8'`).
- Use `htmlspecialchars()` for HTML text and attribute values. Use prepared statements for SQL, and the appropriate encoding for URLs, JavaScript or CSS.
- Combine it with validation, for example [Email Validation]({{ '/usecases/email-validation/' | relative_url }}), so data is checked when received and escaped when displayed.
- Do not rely on `strip_tags()` alone to prevent XSS.

## Related concepts

- [XSS (Cross-Site Scripting)]({{ '/exploits/xss/' | relative_url }}) — how XSS is exploited and defended against with `str_replace()` and `htmlspecialchars()`
- [htmlspecialchars (regex section)]({{ '/regex/htmlspecialchars/' | relative_url }})
- [Email Validation]({{ '/usecases/email-validation/' | relative_url }})
- [URL Validation]({{ '/usecases/url-validation/' | relative_url }})
