# Contributing to Oracle LiveLabs for APEX AI

*Copyright (c) 2016, Oracle and/or its affiliates. All rights reserved.*

Send workshop feedback through the help channels in [README.md](README.md). Report suspected vulnerabilities privately using [SECURITY.md](SECURITY.md).

## Code contributions

If the maintainers invite a pull request with new code, sign the Oracle Contributor Agreement (OCA). Sign off each code commit using the name and email address on your OCA record. Maintainers verify the signed agreement before accepting code contributions. [Oracle Contributor Agreement](https://oca.opensource.oracle.com/).

```bash
git commit --signoff
```

The command adds this line to the commit message.

```text
Signed-off-by: Your Name <you@example.org>
```

## Review workshop files before committing

- Use synthetic data and placeholder credentials in prompts, notebooks, scripts, and examples.
- Store AI API keys and cloud credentials in the appropriate secret store. Keep keys, wallets, live tokens, and private endpoints out of Git.
- Check APEX exports, screenshots, and attachments for sensitive workspace details, personal data, and internal URLs. Include OCI Object Storage pre-authenticated request URLs only when the links are approved for public distribution.
- Run the affected lab in a clean workspace. Include the tested APEX version and AI service in the pull request description.
