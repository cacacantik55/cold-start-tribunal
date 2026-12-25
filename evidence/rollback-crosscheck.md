# Rollback cross-check: CLI vs HTTP alias vs MCP get_alias (25 Dec 2026 evening)
- Before: alias served TRIBUNAL-V3; MCP get_alias reported the V3 deployment.
- CLI rollback to the V2 deployment: "Success!" in 2s.
- Polls every 5s for 90s (19 polls, cache-busted): alias marker stayed TRIBUNAL-V3 every poll; MCP get_alias kept reporting the V3 deployment every poll.
- CLI promote back to V3: "Success!" in 1s; alias and MCP unchanged (already V3).
- Conclusion (observed behaviour, not root cause): rollback Success did not change what users or MCP see within 90s. Two independent surfaces agreed against the CLI.
- Raw polls: rollback-crosscheck.json in this folder.
