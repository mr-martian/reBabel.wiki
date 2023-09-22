# User Protocol

The following are requests sent from the client to the server via HTTP POST requests. Request and response bodies are always JSON objects.

## `/createProject`

| Parameter | Type | Notes |
|-----------|------|-------|
| `project` | `str` | ID of the new project |

| Output Key | Type | Notes |
|------------|------|-------|
| `message` | `str` | |

Create a new project with ID `project`. Returns HTTP 400 if the ID is already in use.

## `/createType`

| Parameter | Type | Notes |
|-----------|------|-------|
| `project` | `str` | project ID |
| `type` | `str` | name of new unit type |

| Output Key | Type | Notes |
|------------|------|-------|
| `message` | `str` | |

Create a new unit type named `type` in project `project`. The `meta:active` feature will be added automatically.

## `/createUnit`

| Parameter | Type | Notes |
|-----------|------|-------|
| `project` | `str` | project ID |
| `type` | `str` | type of new unit |

| Output Key | Type | Notes |
|------------|------|-------|
| `id` | `int` | ID of the newly created unit |

Creates a new unit with type `type` and sets the `meta:active` feature to `false`.

## `/get`

| Parameter | Type | Notes |
|-----------|------|-------|
| `project` | `str` | project ID |
| `item` | `int` | ID of the unit |

Retrieve a unit from the database.

For the output of this endpoint, see [[Annotation Interchange Format]].

## `/setFeature`

| Parameter | Type | Notes |
|-----------|------|-------|
| `project` | `str` | project ID |
| `item` | `int` | unit being updated |
| `features` | (see below) | list of feature updates |
| `user` | `str` | username of the person confirming these features |
| `confidence` | `int` | confidence score for these features |

| Output Key | Type | Notes |
|------------|------|-------|
| `updates` | `int` | the number of updates performed |

The parameter `features` must be an array of objects with the keys `tier` and `feature`, both of type `str`, and `value`, of the appropriate type for that tier and feature.

Adds the listed values to the feature set of the specified unit, setting the update time to the current time and marking any prior values as inactive.

## `/query`

See [[Queries]].

# Annotation Module Protocol

The following are requests sent from the server to the module. The names and ports of the endpoints are specified in the server configuration files. The names given here are examples.

| Endpoint | Action | Parameters | Output |
|----------|--------|------------|--------|
| `/predict` | Generate feature distributions for a unit | `project`, `unit` | `features` (`id`, `tier`, `feature`, `values`) |
| `/correct` | Send user selection back to module for parameter updates | `project`, `unit`, `features` (`id`, `tier`, `feature`, `value`) | `updated` |
| `/lastUpdated` | Return the timestamp of the last update to the module parameters | | `time` |
