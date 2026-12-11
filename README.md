# CVE-2026-133995: LM Studio MCP tool schema code injection

**Product:** LM Studio builds older than 0.4.16 should be treated as affected
**Fix:** update to **0.4.22+1 or later**. Version 0.4.16 fixed this issue, while 0.4.22+1 fixes the later model downloader issue CVE-2026-119979.
**Full writeup:** [LM Studio turned an MCP tool schema into code, with no login needed (CVE-2026-133995)](https://hol.org/blog/lm-studio-mcp-rce) on hol.org

This is a defensive companion to the HOL writeup. It covers the exposure check, the fix, workarounds and what to review afterwards. It contains no exploit code.

## Summary

CVE-2026-133995 concerns LM Studio generating code from an MCP tool schema without validating the schema first. The issue could let a remote attacker run code under the account LM Studio runs as. The post says LM Studio fixed it in 0.4.16, and advises treating anything older than 0.4.16 as affected because the CVE record lists only 0.4.12 and leaves other versions unknown.

The post reports no exploitation in the wild. It also covers four other LM Studio bugs: CVE-2026-133994, CVE-2026-133992, CVE-2026-133989 and CVE-2026-133991.

## Are you exposed?

Check the installed build on the app's About screen. Builds older than 0.4.16 should be treated as affected. The post notes that the CVE record lists only 0.4.12 as affected, so version matching against that record may miss other affected builds.

Review server settings, including whether **Serve on Local Network** is enabled, whether **Require Authentication** is enabled, and whether **Allow per-request MCPs** is needed. Review the servers listed in `mcp.json` for entries nobody remembers adding.

## Fix

Update to 0.4.22+1 or later. Version 0.4.16 fixed CVE-2026-133995, but the post notes that CVE-2026-119979 is fixed in 0.4.22+1.

Unless something depends on per-request MCPs, switch **Allow per-request MCPs** off. Review the configured servers in `mcp.json`. Check the server exposure and authentication settings as appropriate for how the installation is used.

See [MITIGATION.md](MITIGATION.md) and [DETECTION.md](DETECTION.md).

## HOL Guard

HOL Guard is free and open source. It watches what AI coding tools and local processes do on the machine where the work happens, so risky steps such as changing LM Studio server settings or editing MCP configuration can be held for your approval instead of running silently.

- Install: <https://hol.org/guard/install> (macOS 13 or later on Apple silicon, Windows x64, Linux x86_64, plus a one-command terminal install)
- After installation, `hol-guard doctor` confirms the daemon is running and the intercept layer is active.

## Sources

- HOL: <https://hol.org/blog/lm-studio-mcp-rce>
- Zero Day Initiative, ZDI-26-1121: <https://www.zerodayinitiative.com/advisories/ZDI-26-1121/>
- CVE record for CVE-2026-133995: <https://www.cve.org/CVERecord?id=CVE-2026-133995>
- LM Studio changelog, version 0.4.16: <https://lmstudio.ai/changelog/lmstudio/lmstudio-v0.4.16>
- LM Studio docs, server settings: <https://lmstudio.ai/docs/developer/core/server/settings>
- CVE record for CVE-2026-119979: <https://www.cve.org/CVERecord?id=CVE-2026-119979>