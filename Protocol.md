# User Protocol

The following are requests sent from the client to the server.

| Endpoint | Action | Parameters | Output |
|----------|--------|------------|--------|
| `/get` | Retrieve a particular unit | `project`, `id` | `item`, `prev`, `next` |
| `/query` | Find units of a certain type | `project`, `units`, `conditions` | (see [[Queries]]) |
| `/setFeature` | Select or update features for a particular unit | `project`, `id`, `features` (`tier`, `feature`, `value`), `user`, `confidence` | ??? |
| `/history` | List recent changes to a unit | `project`, `id` | ??? |

# Annotation Module Protocol

The following are requests sent from the server to the module. The names and ports of the endpoints are specified in the server configuration files. The names given here are examples.

| Endpoint | Action | Parameters | Output |
|----------|--------|------------|--------|
| `/predict` | Generate feature distributions for a unit | `project`, `unit` | `features` (`id`, `tier`, `feature`, `values`) |
| `/correct` | Send user selection back to module for parameter updates | `project`, `unit`, `features` (`id`, `tier`, `feature`, `value`) | `updated` |
| `/lastUpdated` | Return the timestamp of the last update to the module parameters | | `time` |
