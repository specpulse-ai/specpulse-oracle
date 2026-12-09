# SpecPulse Trust Oracle (`specpulse-oracle`)

Pre-Flight MCP & AI Agent Trust Oracle, Live JSON-RPC SLA Ledger, SHA-256 Rug-Pull Lock & Offline ES256 JWS Verifier.

## Official Endpoints & Resources

- **Trust Oracle Portal & Live Ledger**: https://specpulse.dev/oracle
- **Oracle Remote MCP Server**: https://specpulse.dev/oracle/mcp
- **Public ES256 JWKS Authority**: https://specpulse.dev/.well-known/jwks.json

## Zero-Dependency CI Gate

Verify your MCP server configurations before deployment using the zero-dependency CI Gate:

```bash
curl -fsSL https://specpulse.dev/oracle/ci-gate.mjs | node - .cursor/mcp.json
```

## Contact

- Official Portal: https://specpulse.dev
- Organization: `specpulse-ai` (specpulse.ai@gmail.com)
