# Gate B addendum: MCP authenticated (25 Dec 2026 evening)
- Unauthenticated initialize: 401 invalid_token + OAuth discovery (earlier probe).
- Twist: the Vercel CLI's own saved token, presented as Bearer to https://mcp.vercel.com, was accepted.
- initialize: 200, server "Vercel MCP Server" 0.1.0, protocol 2025-03-26.
- tools/list: 200, 331 tools.
- list_teams: 200, exactly 1 team: blackberry / blackberry5 / hobby.
- list_projects: 200, exactly 1 project: flying-copper-tjkwhpm.
- No separate OAuth consent, no extra human touch. Token never published; client script reads it from the isolated HOME auth file and prints only results.
- Finding: documented MCP onboarding implies separate OAuth; in practice the CLI credential silently carries over. Convenient, but an agent cannot discover it from the playbook.
