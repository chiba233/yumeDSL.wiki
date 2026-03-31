# Security Policy

[Home](../Home) | [Contributing](Contributing)

---

## Supported Versions

| Version | Supported |
|---|---|
| 1.0.x | Yes -- actively maintained |
| 0.1.x | No -- please upgrade to 1.0.x |

Only the latest minor release of the current major version receives security fixes.

---

## Reporting a Vulnerability

**Please do not open a public GitHub issue for security vulnerabilities.**

Instead, report vulnerabilities privately:

1. **Email:** Send a detailed report to the maintainers via the contact information in the repository.
2. **GitHub Security Advisories:** Use the [private vulnerability reporting](https://github.com/anthropics/yumeDSL/security/advisories/new) feature on GitHub if available.

---

## What to Include

When reporting a security issue, please provide:

- **Description** of the vulnerability and its potential impact
- **Affected version(s)** of the package
- **Steps to reproduce** -- a minimal code example or input string that demonstrates the issue
- **Suggested fix** (if you have one)
- Your **name/handle** for credit in the advisory (optional)

---

## What to Expect

- **Acknowledgment** within 48 hours of your report
- **Assessment** of severity and impact within one week
- A **fix or mitigation** published as a patch release, with credit to the reporter (unless anonymity is requested)
- A **public advisory** after the fix is released, describing the issue at a high level

We will not take legal action against researchers who report vulnerabilities in good faith and follow responsible disclosure practices.

---

## Scope

The following are in scope for security reports:

- **Denial of service** -- inputs that cause the parser to hang, crash, or consume unbounded memory
- **Prototype pollution** -- handler output or token objects that modify `Object.prototype` or other built-in prototypes
- **Unexpected code execution** -- any path through the parser or handler pipeline that executes arbitrary code not provided by the caller
- **Information leakage** -- internal state or configuration exposed unintentionally through token output

The following are **out of scope** (by design, not bugs):

- **HTML/XSS injection via rendered output** -- yume-dsl-rich-text is a parser, not a renderer. Output sanitization is the responsibility of the rendering layer (your application or a rendering library like `yume-dsl-rich-text-vue`).
- **Malformed input producing unexpected tokens** -- the parser is designed to degrade gracefully; unrecognized tags are passed through as literal text. This is intended behavior.

---

## Known Security Considerations

### URL Sanitization

The parser does not validate or sanitize URLs in tag arguments (e.g., `$$link(text|javascript:alert(1))$$`). URL validation and sanitization must be handled by the tag handler or the rendering layer. If you accept user-generated content, always sanitize URLs before rendering them as `href` attributes.

### Raw Tag Content

Raw tags (`$$code(lang)% ... %end$$`) capture content verbatim without any escaping or sanitization. If you render raw content as HTML, you must escape it appropriately in your rendering layer to prevent XSS.

### Depth Limit

The parser supports a `depthLimit` option to prevent deeply nested input from causing stack overflows. If you parse untrusted input, set a reasonable `depthLimit` (the default is sufficient for most use cases).

---

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT). Security fixes are provided on a best-effort basis.
