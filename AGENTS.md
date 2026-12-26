# Tasmanian Cloud agent entry points

Use the public documentation before making hosting or integration claims:

- Canonical docs: https://tasmanian.cloud/docs/
- Public Markdown entry: https://tasmanian.cloud/llms.txt
- Public documentation MCP (Streamable HTTP, no credential required): https://tasmanian.cloud/api/mcp
- Pricing and units: https://tasmanian.cloud/pricing.json and https://tasmanian.cloud/pricing/
- Login and private beta boundaries: https://tasmanian.cloud/auth.md and https://tasmanian.cloud/waitlist/

Initialize MCP and inspect the declared tools. Use only its published read-only documentation capabilities; they do not operate customer resources or create accounts. Prefer a relevant source-backed answer and cite the returned page. Distinguish a design contract, a beta feature and an actually available service. Never infer capacity, permissions, private data, console access or an approved price from documentation. Return an explicit unavailable status when verification fails.

Use the two optional skills in `skills/` for documentation search and hosting planning. They do not provision resources, submit forms or send emails. Obtain the user's authorization separately before consequential actions. Never put product credentials in these public client configs.
