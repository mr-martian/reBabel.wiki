# Core Project Database

## `objects`

| Field | Type | Notes |
|-------|------|-------|
| `id` | `integer primary key` | ID of the unit |
| `type` | `text` | unit type |
| `created` | `timestamp` | date of initial creation |
| `active` | `bool` | whether the unit is in use (not deleted) |

## `tiers`

| Field | Type | Notes |
|-------|------|-------|
| `tier` | `text` | tier name |
| `feature` | `text` | feature name |
| `unittype` | `text` | type of unit this applies to |
| `valuetype` | `text` | type of the value of this feature (from `str`, `int`, `bool`, `ref`) |

## `int_features`, `bool_features`, `str_features`, `ref_features`

| Field | Type | Notes |
|-------|------|-------|
| `id` | `int` | unit ID |
| `feature` | `str` | feature name (`[tier]:[feature]` TODO: should this just be 2 columns?) |
| `value` | depends | the type in the table name (`ref` is `int`) |
| `user` | `str` | username if this is a selected feature or `null` if it was predicted by an annotation module |
| `confidence` | `int` | the confidence score of this value |
| `date` | `timestamp` | last edited |
| `probability` | `float` | probability of this value (if predicted by an annotation module) |
| `active` | `bool` | whether this is the current value or part of the edit history |

## `relations`

| Field | Type | Notes |
|-------|------|-------|
| `parent` | `int` | ID of the parent |
| `parent_type` | `str` | unit type of the parent |
| `child` | `int` | ID of the child |
| `child_type` | `str` | unit type of the child |
| `isprimary` | `bool` | whether this relation should be returned in requests for the parent of `child` |
| `active` | `bool` | whether this is a current relation or part of the edit history |
| `date` | `timestamp` | last edited |

# Frontend Database

## `Project`

| Field | Type | Notes |
|-------|------|-------|
| `name` | `str` | project name |
| `owner` | `User` | administrator of this project |
| `fields` | `JSON` | copy of the information in `tiers` table |

## `ProjectAccess`

| Field | Type | Notes |
|-------|------|-------|
| `project` | `Project` | the project |
| `user` | `User` | the user |
| `read_fields` | `JSON` | which fields the user can read |
| `write_fields` | `JSON` | which fields the user can write |
| `admin` | `bool` | whether the user has administrative access to the project |

## `StandardTier`

A standardized tier which can be copied to a new project.

| Field | Type | Notes |
|-------|------|-------|
| `name` | `str` | tier name |
| `owner` | `User` | creator/maintainer of this tier |
| `description` | `str` | description of the tier |
| `fields` | `JSON` | the fields of this tier |
