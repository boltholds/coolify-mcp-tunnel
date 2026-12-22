# Coolify MCP Tunnel

A Docker Compose service for connecting a self-hosted Coolify MCP server to OpenAI Secure MCP Tunnel. Uses the official OpenAI tunnel-client container. No public domain or inbound ports are needed for this service.

## Deploy using Coolify

1. Create a tunnel in [OpenAI Platform](https://platform.openai.com/settings/organization/tunnels), associate it with the intended ChatGPT workspace, and obtain a restricted runtime key with Tunnels Read + Use.
2. Enable MCP on the Coolify instance. Create a team-scoped Coolify API token (start with read permission).
3. In Coolify select New Resource, connect this Git repository, choose Docker Compose as the build pack, and use `/docker-compose.yml`.
4. In the resource's Environment Variables UI, fill these required runtime variables. Keep secret values locked and do not enable build-time exposure.

| Variable | Value |
| --- | --- |
| `CONTROL_PLANE_TUNNEL_ID` | Actual OpenAI tunnel ID |
| `CONTROL_PLANE_API_KEY` | OpenAI tunnel runtime API key (secret) |
| `MCP_SERVER_URL` | Full Coolify MCP HTTPS URL including /mcp, reachable from the container |
| `COOLIFY_API_TOKEN` | Complete Coolify API token without the Bearer prefix (secret) |
| `TUNNEL_CLIENT_VERSION` | Optional image tag; default v0.0.23 |

Coolify extracts the variable references from Compose. Values may be entered directly or set to Coolify shared-variable references (for example `{{environment.COOLIFY_API_TOKEN}}` if that shared variable already exists). Coolify does not automatically generate credentials for an existing team or OpenAI tunnel. Do not copy real values into Git, chat, logs, or screenshots.

5. Leave Domains and port mappings empty. Deploy. The container needs outbound HTTPS to OpenAI and connectivity to the configured MCP server.
6. Review the resource logs. Confirm successful MCP initialization and active tunnel polling. A running container alone is not proof of connectivity. Do not run multiple instances for the same tunnel unless explicitly supported by the upstream deployment model.
7. In ChatGPT Plugins, select Add custom MCP server, Connection: Tunnel, select the same tunnel ID, and choose No authentication for the MCP app: the tunnel client supplies the upstream Coolify Bearer credential locally. Access to the tunnel must be limited to the intended OpenAI organization/workspace. Verify with a read-only infrastructure query before enabling additional token permissions.

## Credential handling

The container resolves COOLIFY_AUTH on the final MCP hop and sends it only to the configured MCP server origin. MCP payloads and tool results travel through the OpenAI tunnel. Do not configure conflicting connector-forwarded Authorization headers.

The local status listener binds to loopback inside the container; it is not publicly exposed. If migration is needed, stop the old tunnel client before starting this one. Do not stop Coolify itself.

## Optional local testing

With Docker Compose installed, copy .env.example to .env, fill in values privately, and run:

```sh
docker compose config --quiet
docker compose up -d
docker compose logs -f tunnel-client
```

Avoid printing the fully resolved Compose configuration because it may contain credentials.

## References

- [OpenAI Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels)
- [OpenAI tunnel-client configuration](https://github.com/openai/tunnel-client/blob/master/docs/configuration.md)
- [OpenAI tunnel-client Docker deployment](https://github.com/openai/tunnel-client/blob/master/docs/deployment/docker.md)
- [Coolify Compose environment variables](https://coolify.io/docs/applications/configuration/environment-variables)
