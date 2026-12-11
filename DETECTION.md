# CVE-2026-133995 detection notes

The post reports no exploitation in the wild. It also notes that the CVE record lists only 0.4.12 as affected, so a scanner matching only that affected version may miss builds 0.4.13 through 0.4.15. Treat builds older than 0.4.16 as affected.

## What to review

- Check the installed build on LM Studio's About screen.
- Review whether Serve on Local Network and Require Authentication are enabled, and whether Allow per-request MCPs is needed.
- Review the servers listed in `mcp.json` for entries nobody remembers adding.
- Check whether the installation has been updated beyond 0.4.16, because the post identifies CVE-2026-119979 as fixed in 0.4.22+1.

Writeup: https://hol.org/blog/lm-studio-mcp-rce