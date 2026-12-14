# mcp-registry

The MCP server catalog behind our ToolHive Registry Server. Members browse it from the ToolHive desktop app (Settings > Registry > Registry Server API) or `thv`, after signing in.

`registry.json` is the catalog, in ToolHive's upstream registry format. The server syncs it from `main`.

## Add a server

1. Add one entry to `data.servers` in a pull request, one server per PR. Copy the shape of an existing entry: `name` (`io.github.jrmatherly/<server>`), `title`, `description`, `version`, and `remotes` with the server's URL.
2. Validate it:

   ```bash
   uvx check-jsonschema --schemafile https://raw.githubusercontent.com/stacklok/toolhive-core/main/registry/types/data/upstream-registry.schema.json registry.json
   ```

This repository is public: add no internal hostname, address or credential.
