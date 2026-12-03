# asdf-socialmediascraper-mcp

Provider-maintained, MIT-licensed asdf plugin for the existing SocialMediaScraper Node stdio MCP development archive. Prepared with AI assistance. The complete-Git-URL installation was verified on 2026-12-03 using asdf 0.20.2 and Node 22.23.5 on Ubuntu 24.04 x86_64. Official shortname-index review is separate; a public repository or index PR alone does not establish shortname availability.

[SocialMediaScraper website](https://socialmediascraper.org/) · [API documentation](https://socialmediascraper.org/docs/) · [20 scenario guides](https://github.com/aistudio12/socialmediascraper-mcp/blob/724ae6103d7f12b5212e3e60ad5399f2b64fd36e/docs/skills/index.md)

## Prerequisites and installation

Install asdf separately. The completed test used asdf 0.20.2 on standard Ubuntu 24.04 x86_64. This plugin also requires an existing Node.js>=20, npm, Bash, tar and Git. It does not install another runtime/plugin or alter shell profile files. Only0.1.1 is currently listed so that new releases cannot silently reuse old checksums. macOS, Windows and other architectures have not been verified.

Use the complete Git URL, the installation form recommended by asdf. [The actual installation run](https://github.com/shisan12323/asdf-socialmediascraper-mcp/actions/runs/47034671127) verifies the callback source at `f841c1eba942c4acced841e664a4c7a87f31ea2f`. This form does not depend on a merged shortname-index entry:

```sh
asdf plugin add socialmediascraper-mcp https://github.com/shisan12323/asdf-socialmediascraper-mcp.git
asdf install socialmediascraper-mcp 0.1.1
asdf set socialmediascraper-mcp 0.1.1
asdf which socialmediascraper-mcp
```

The command is an MCP stdio server, not a CLI that prints a help/version screen. It waits for protocol input. For an MCP client, use the absolute path returned by `asdf which`; Node must also be on that client's PATH. Example configuration, replacing the command path:

```json
{
  "mcpServers": {
    "socialmediascraper": {
      "command": "/absolute/path/from-asdf-which/socialmediascraper-mcp",
      "env": {
        "SOCIALMEDIASCRAPER_ENABLE_PAID_REQUESTS": "false",
        "SOCIALMEDIASCRAPER_PROCESS_BUDGET_USD": "0"
      }
    }
  }
}
```

No GUI/model-client installation is claimed by a stdio test.

## Local request planning

The four Node tools are `search_operations`, `inspect_operation`, `preview_request` and `execute_request`. Search the dated bundled catalog, then inspect an operation before preparing inputs. Discovery/schema/previews require no provider key and do not fetch social data. A synthetic `preview_request` example is:

```json
{
  "operation_id": "tiktok_profile",
  "parameters": {"handle":"synthetic_asdf_example"},
  "idempotency_key":"asdf-synthetic-preview"
}
```

This is synthetic input, not a real user profile or provider response. A preview contains a planned URL, dated estimated costs, the idempotency key and `request_sent:false`. Unexpected fields or unknown operation IDs return errors. Inspect schemas rather than copying Node arguments into the distinct Python adapter.

## Integrity, fees and scope

The original v0.1.1 archive has35,283 bytes and SHA256 `98d24faf67114de1596645e40f5808fe514c0acec27a0b8c410aa735439fcc0e`. The download callback SHA256-verifies the archive, immutable dependency shrinkwrap and original smoke test before extraction/use, with a 60-second timeout per resource. Installation itself requires network access to GitHub and the public npm registry; local MCP discovery/previews do not require provider network calls. Install verifies the lock/test again, runs `npm ci --omit=dev --ignore-scripts`, checks all eight production dependency versions, and only then moves the staged installation into asdf's destination. npm user/global configuration is isolated for this public dependency install. License files are retained. No archive, binary or dependency code is committed to this plugin repository.

The adapter/planner/executor/catalog and original release archive are unchanged. This is an installer, not a new SDK or an asdf-certified API provider. The archive is version0.1.1 while its unchanged MCP `serverInfo.version` reports0.1.0. The197-operation catalog is dated; current provider optional headers, fields, prices and availability may differ.

The MIT client/plugin is free software. Real social-data execution needs a separate provider account, key and payment. `execute_request` is disabled by default; a user can deliberately enable it with the documented environment, positive process budget and explicit price/version confirmation. Local estimates/process budgets are not account-level billing caps. An ambiguous paid failure must not be automatically retried. This plugin does not permanently disable the adapter's opt-in execution feature.

The completed CI performed real asdf add/install/set/shim calls and passed the original 18 stdio assertions, with no provider key and paid execution disabled. It also checked unknown versions/refs, rejected a tampered lock, and verified uninstall/plugin removal. The forced 60-second network-timeout path was not tested. The reusable smoke script retains its historical `HOMEBREW_MCP_PREVIEW_OK` marker name; no Homebrew installation is involved. No hosted OAuth, live paid request or model call is claimed.

## Removal

```sh
asdf uninstall socialmediascraper-mcp 0.1.1
asdf plugin remove socialmediascraper-mcp
```

Node/npm remain separately managed prerequisites. A submitted shortname-index PR is a review request until merged; long-form plugin availability and index acceptance are recorded separately.

[Official index review request #1197](https://github.com/asdf-vm/asdf-plugins/pull/1197) is open; this is not a merged shortname-index entry.
