# CVE-2026-133995 mitigation

1. **Update LM Studio to 0.4.22+1 or later.** Version 0.4.16 fixed CVE-2026-133995. The later version also addresses CVE-2026-119979, which the post says is fixed in 0.4.22+1.
2. **Review server exposure and authentication settings.** Check whether Serve on Local Network and Require Authentication are configured as needed.
3. **Disable Allow per-request MCPs if they are not needed.** Review the configured servers in `mcp.json` for entries nobody remembers adding.

The post says builds older than 0.4.16 should be treated as affected, although the CVE record lists only 0.4.12.

Writeup: https://hol.org/blog/lm-studio-mcp-rce