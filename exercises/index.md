---
layout: default
title: Exercises
nav_order: 4
permalink: /exercises/
---

# Exercises

Challenge yourself with practical problems and solutions. Try to solve each exercise before opening the solution.

## Beginner

### 1. Match a hex color

Write a regex that matches a three- or six-digit hexadecimal color code such as `#fff` or `#1a2b3c`, and nothing else.

<details>
<summary>Show solution</summary>
<div markdown="1">

```regex
^#([0-9A-Fa-f]{3}|[0-9A-Fa-f]{6})$
```

`^` and `$` anchor the whole string. The group `([0-9A-Fa-f]{3}|[0-9A-Fa-f]{6})` allows either three or six hexadecimal digits.

</div>
</details>

### 2. Validate a username

A username must be 3 to 16 characters long and may only contain letters, digits and underscores.

<details>
<summary>Show solution</summary>
<div markdown="1">

```regex
^[A-Za-z0-9_]{3,16}$
```

`[A-Za-z0-9_]` is the allowed character class and `{3,16}` limits the length.

</div>
</details>

### 3. Extract numbers from text

Given the string `Order 42 costs 19 dollars`, write a pattern that finds both numbers.

<details>
<summary>Show solution</summary>
<div markdown="1">

```regex
\d+
```

`\d+` matches one or more digits and finds `42` and `19` when used with a global search (`/\d+/g` in JavaScript, `re.findall(r"\d+", text)` in Python).

</div>
</details>

## Intermediate

### 1. Validate a date (YYYY-MM-DD)

Write a regex that accepts dates in the format `YYYY-MM-DD` where the month is between `01` and `12` and the day is between `01` and `31`.

<details>
<summary>Show solution</summary>
<div markdown="1">

```regex
^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$
```

- `\d{4}` matches the year.
- `(0[1-9]|1[0-2])` matches months `01` to `12`.
- `(0[1-9]|[12]\d|3[01])` matches days `01` to `31`.

The pattern checks the format only: it accepts `2026-02-31` because regex does not know how many days each month has.

</div>
</details>

### 2. Find a repeated word

Write a regex that finds a word repeated twice in a row, such as `is` in `this is is a test`.

<details>
<summary>Show solution</summary>
<div markdown="1">

```regex
\b(\w+)\s+\1\b
```

`(\w+)` captures the first word, `\s+` matches the whitespace between them and `\1` is a backreference that must match the same word again. `\b` marks word boundaries.

</div>
</details>

### 3. Validate a 24-hour time

Write a regex that accepts times in the format `HH:MM`, from `00:00` to `23:59`.

<details>
<summary>Show solution</summary>
<div markdown="1">

```regex
^([01]\d|2[0-3]):[0-5]\d$
```

`([01]\d|2[0-3])` matches hours `00` to `23` and `[0-5]\d` matches minutes `00` to `59`.

</div>
</details>

## Advanced

### 1. Strong password check

A password must be at least 8 characters long and contain at least one lowercase letter, one uppercase letter, one digit and one special character (anything that is not a letter or a digit).

<details>
<summary>Show solution</summary>
<div markdown="1">

```regex
^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[^A-Za-z0-9]).{8,}$
```

Each lookahead checks one requirement without consuming characters:

- `(?=.*[a-z])` requires a lowercase letter.
- `(?=.*[A-Z])` requires an uppercase letter.
- `(?=.*\d)` requires a digit.
- `(?=.*[^A-Za-z0-9])` requires a special character.
- `.{8,}` requires at least 8 characters in total.

</div>
</details>

### 2. Validate an IPv4 address

Write a regex that accepts only valid IPv4 addresses, where each octet is between 0 and 255.

<details>
<summary>Show solution</summary>
<div markdown="1">

```regex
^(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}$
```

See [IPv4 Address]({{ '/regex/ip-address/' | relative_url }}) for the full explanation.

</div>
</details>

### 3. Match an HTML element

Write a regex that matches a simple HTML element and captures its tag name and its content, for example `<p>Hello</p>`. The closing tag must be the same as the opening tag.

<details>
<summary>Show solution</summary>
<div markdown="1">

```regex
^<([a-z][a-z0-9]*)>(.*?)</\1>$
```

Use the flags `i` (case-insensitive) and `s` (dot matches newlines). `([a-z][a-z0-9]*)` captures the tag name, `(.*?)` lazily captures the content and `\1` requires the closing tag to match the opening one.

Regular expressions are not a full HTML parser. For real documents, use an HTML parser instead.

</div>
</details>
