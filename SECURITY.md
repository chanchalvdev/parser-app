# Security policy

This platform processes untrusted archives and credential dumps, so security
reports are taken seriously.

## Reporting a vulnerability

Please report privately through GitHub:
**Security → Report a vulnerability** on this repository
(https://github.com/chanchalvdev/parser-app/security/advisories/new).

Include the steps to reproduce and, if you can, a minimal test archive. Do not
include real credentials or breach data.

You can expect an acknowledgement within 3 working days and an update on the
fix within 14 days.

## In scope

- Archive extraction escapes: path traversal, symlinks, zip bombs, limit bypasses
- Plaintext credentials reaching storage, logs or the search index
- Authentication and tenant-isolation bypasses in the API
- Injection in parsers, queries or the search layer

## Supported versions

Only the latest release on `master` receives security fixes.
