- MCP is becoming the standard protocol for agent-to-tool communication.
- 30+ CVEs filed in 60 days. 82% of MCP implementations have path traversal
  vulnerabilities. Anthropic's own reference server had three CVEs.
- Every existing MCP gateway inspects individual requests.
- The real attacks happen across sequences of valid requests.
- Flint detects dangerous behavior across a session, even when every
  individual call is authorized.
- One-line thesis and a link to the repo.