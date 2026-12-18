---
layout: default
title: Email Validation
parent: Use Cases
nav_order: 1
permalink: /usecases/email-validation/
---

# Email Validation in a Registration Form

Difficulty: Beginner

## Scenario

A visitor signs up with an email address. Before creating the account, the server checks that the address has a valid format and normalizes it.

## Objective

Reject obviously malformed addresses early while keeping the rule simple and predictable.

## Pattern

`^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$`

See [Email Validation]({{ '/regex/email-validation/' | relative_url }}) for the full explanation of the pattern.

## Example (PHP)

```php
<?php
function isValidEmail(string $email): bool
{
    $email = trim($email);

    return preg_match('/^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$/', $email) === 1;
}

isValidEmail('user@gmail.com');   // true
isValidEmail('user@gmail');       // false
```

## Example (JavaScript)

```js
const emailPattern = /^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$/;

function isValidEmail(email) {
  return emailPattern.test(email.trim());
}

isValidEmail("user@gmail.com"); // true
isValidEmail("user@");          // false
```

## Valid examples

- `user@gmail.com`
- `john.doe@example.org`
- `first_last+tag@sub.example.co.uk`

## Invalid examples

- `user@` — nothing after the at sign
- `@gmail.com` — nothing before the at sign
- `user@gmail` — the top-level domain is missing
- `user name@gmail.com` — spaces are not allowed

## Good practices

- Always validate on the server. Client-side validation is only a convenience for the user.
- Trim whitespace before validating and store the normalized value.
- A regex only proves that the format is plausible. Confirm ownership with a verification email (double opt-in).
- Do not reject valid but unusual addresses, such as addresses with `+` tags or long subdomains, without a good reason.
- Escape the address with [htmlspecialchars]({{ '/regex/htmlspecialchars/' | relative_url }}) when displaying it back in HTML.

## Related concepts

- [Email Validation (regex lesson)]({{ '/regex/email-validation/' | relative_url }})
- [htmlspecialchars]({{ '/regex/htmlspecialchars/' | relative_url }})
- [URL Validation]({{ '/usecases/url-validation/' | relative_url }})
