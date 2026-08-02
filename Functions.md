# Function reference

The connector exposes end-user functions through the Power BI Navigator. Select a function, fill in its form, and choose **Invoke**. Power BI generates the M query automatically.

## Repository class functions

Under **Repositories → selected repository**, every visible, non-abstract class is presented as a function using the class's readable display name.

| Parameter | Description |
|---|---|
| Attributes and relations | Comma-separated technical names such as `A_DESCRIPTION, A_VALID_FROM, RC_REALIZATION` |

`NAME` is always requested, and `ID` is added automatically. The result begins with `ID`, `Type`, and `Name`, followed by the requested attributes and relations. Multiple values and relation targets are combined with `; `.

Use the matching table under **Relation and Attribute Names** to find the technical names accepted by the function.

## Functions folder

| Function | Purpose |
|---|---|
| Load Class by Technical Name | Load a technical or hidden class using comma-separated attribute/relation names |
| Load Relation Table | Build a bridge table between a source class and target class |
| List Available Repositories | List repository IDs and readable repository names |
| List Saved Searches | List saved searches available in a repository |
| Execute Saved Search | Execute a saved search with automatic paging |
| List Available Classes | List visible, non-abstract metamodel classes |
| List Class Notebook A/R | Recursively list fields exposed in a class notebook |

## Load Class by Technical Name

Use this when a class is not shown below a repository, for example because it is technical or hidden.

| Parameter | Required | Description |
|---|---:|---|
| Technical class name | Yes | Metamodel name such as `C_APPLICATION_COMPONENT` |
| Attributes and relations | Yes | Comma-separated technical names |
| Repository ID | No | Defaults to the first available repository |

The output follows the same `ID`, `Type`, `Name`, then fields layout as repository class functions.

## Load Relation Table

Builds a relation/bridge table suitable for creating relationships in Power BI's Model view.

| Parameter | Required | Description |
|---|---:|---|
| Source class | Yes | Technical source class name |
| Relation | Yes | Technical relation name |
| Target class | Yes | Technical target class name |
| Direction | No | `BOTH` (default), `INCOMING`, or `OUTGOING` |
| Repository ID | No | Defaults to the first available repository |

## List Available Repositories

Takes no parameters. Returns the exact **Repository ID** values accepted by repository-aware functions together with readable repository names.

Use this function when the wanted repository is not the first repository available to the signed-in user.

## List Saved Searches

| Parameter | Required | Description |
|---|---:|---|
| Repository ID | No | Defaults to the first available repository |
| Scope | No | `ALL` (default), `OWN`, or `PUBLISHED` |

The result includes repository ID, saved search ID, name, description, owner, and publication status.

## Execute Saved Search

| Parameter | Required | Description |
|---|---:|---|
| Saved search ID | Yes | Copy from **List Saved Searches**; surrounding `{}` are accepted |
| Repository ID | No | Defaults to the first available repository |
| Additional attributes | No | Comma-separated technical attribute names |
| Additional relations | No | Comma-separated technical relation names |
| Include saved-query columns | No | `true` by default; `false` returns only explicitly added fields plus identity fields |

The connector always requests `NAME`, automatically adds `ID`, retrieves up to 1,000 rows per REST call, follows the total hit count, and combines all pages. The output begins with `ID`, `Type`, and `Name`; all saved and additional attributes/relations follow as flattened columns.

## List Available Classes

Takes no parameters. Returns visible, non-abstract classes from the metamodel. Use it to discover class technical names.

## List Class Notebook A/R

| Parameter | Required | Description |
|---|---:|---|
| Technical class name | Yes | The class whose notebook should be inspected |

The function recursively parses notebook groups and returns the attribute/relation technical names exposed for that class.

## Performance guidance

- Request only the attributes and relations used by the report.
- Prefer one class query with a small field set over loading all possible columns.
- Use a relation table for many-to-many reporting relationships rather than expanding several high-cardinality relations into one class table.
