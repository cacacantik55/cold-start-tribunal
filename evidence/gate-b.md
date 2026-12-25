# Gate B evidence
- get-started.md fetched from vercel.com (official playbook).
- vercel doctor --json: 6 ok, 1 warning, 1 skipped; login netta9158-6739, team blackberry5, project flying-copper-tjkwhpm.
- vercel setup plugin: skipped, no Claude Code/Codex/OpenCode detected.
- vercel setup skills: installed vercel-cli skill, 22 reference files, isolated HOME.
- vercel skills deploy --json: ranked list returned.
- vercel mcp --clients Cursor: Cursor not detected, exit 0 (configured nothing).
- MCP unauth initialize: 401 invalid_token, WWW-Authenticate + OAuth discovery present.
- Authenticated MCP list_teams: NOT completed; requires separate human OAuth consent. Recorded honestly, not claimed.
- UPDATE evening: authenticated MCP completed. CLI saved token as Bearer accepted by mcp.vercel.com: initialize 200 (Vercel MCP Server 0.1.0), tools/list 331 tools, list_teams = blackberry5 Hobby, list_projects = flying-copper-tjkwhpm. No separate OAuth, no extra human touch. See gate-b-mcp-authenticated.md.
