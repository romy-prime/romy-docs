# Project recall

This directory preserves important context that is easy to lose between development sessions.

Prefer concise, factual records with these distinctions made explicit:

- **Decision** — an agreed design or naming choice.
- **Current state** — what the source or machine is configured to do.
- **Validated** — behavior that was actually tested, including test limits.
- **Not validated / pending** — work that must not be described as complete.
- **Historical** — facts that were true at a particular point but may have changed.

Do not store credentials, access tokens, private keys, or other secrets here. Operational observations should include when and where they were checked, because process IDs, filesystem inode numbers, and machine state can change.
