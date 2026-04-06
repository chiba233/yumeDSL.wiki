# Security Policy

[Home](Home) | [Contributing](en-Contributing)

---

## Supported Versions

| Version | Supported |
|---|---|
| 1.x | Yes |
| 0.x | No (development) |

> For detailed security considerations and a safe UGC tutorial, see the [Security wiki page](https://github.com/chiba233/yumeDSL/wiki/en-Security) and [Safe UGC Chat tutorial](https://github.com/chiba233/yumeDSL/wiki/en-Tutorial-Safe-UGC).

---

## Reporting a Vulnerability

**Please do not open a public issue for security vulnerabilities.**

Instead, report them privately via one of the following:

- **GitHub private vulnerability reporting**: Go to the [Security](https://github.com/chiba233/yumeDSL/security/advisories/new) tab and click "Report a vulnerability".
- **Email**: Send details to the repository maintainer (see GitHub profile).

---

## What to Include

1. Description of the vulnerability
2. Steps to reproduce
3. Affected version
4. Impact assessment (if known)

---

## What to Expect

- Acknowledgment within **48 hours**
- Status update within **7 days**
- A fix or mitigation plan for confirmed vulnerabilities

---

## Scope

This policy covers `yume-dsl-rich-text`. It does **not** cover:

- Vulnerabilities in rendering layers you build on top of the parser (that is your application code)
- Denial of service via extremely large input. Use `depthLimit` and input size limits in your application

---

## Known Security Considerations

- **URL sanitization**: The parser does not validate URLs. If you render `link` tags as `<a>` elements, sanitize the `url` field in your rendering layer.
- **Raw content**: `raw` tag content is passed through as-is. If you render it as HTML, escape it appropriately.
- **Depth limit**: For untrusted input, configure a reasonable `depthLimit` and input size limit in the application layer.

---

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT). Security fixes are provided on a best-effort basis.
