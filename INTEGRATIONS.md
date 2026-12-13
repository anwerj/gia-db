# Integrations

GiaDB stores each database in one GitHub repository. This page shows how to connect that repository. Issues hold the records. GiaDB reads and writes them through the GitHub API.

## GitHub

### 1. Create the repository

Create a repository under the account or organization that will own the data. Leave **Issues** enabled. New repositories have Issues enabled.

The screenshots use `anwerj/gia-db-example-store`.

Use that repository for GiaDB records. Every issue that is not a pull request is a resource, including issues already in the repository. Visibility can be public or private. Who can read or change the data follows GitHub's permissions on the repository.

GiaDB calls the GitHub API. A clone, a Git remote, and Git credentials are unnecessary.

### 2. Create a fine-grained personal access token

Open [Fine-grained personal access tokens](https://github.com/settings/personal-access-tokens/new) and generate a new token. On GitHub this is **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.

#### Name, owner, and expiration

![New fine-grained personal access token named GiaDB-Example-Store, resource owner anwerj, expiration 90 days](assets/TokenGeneration1.png)

| Field | Example | What to enter |
|---|---|---|
| Token name | `GiaDB-Example-Store` | A unique name. Resource owners, and anyone who later holds the token, can see it. |
| Description | | Optional. |
| Resource owner | `anwerj` | The account or organization that owns the repository. The token can change resources only for this owner. |
| Expiration | 90 days | A date you choose. The token stops working after that date. |

#### Repository access and permissions

![Only select repositories set to anwerj/gia-db-example-store, Issues read and write, Metadata read-only](assets/TokenGeneration2.png)

| Field | Setting |
|---|---|
| Repository access | **Only select repositories** |
| Selected repository | The database repository, for example `anwerj/gia-db-example-store` |
| Issues | **Read and write**. Issues, comments, assignees, labels, and milestones. |
| Metadata | **Read-only**. GitHub requires this permission. |

Account permissions stay empty.

Choose **Generate token**. GitHub then shows the token value once. Copy it and store it outside the repository. The value looks like `github_pat_...`.

The token needs those two repository permissions. Issues read and write covers creating, reading, updating, closing, and reopening issues, and reading and writing comments. Metadata read-only lets the API see the repository itself.

### 3. Point GiaDB at the repository

`gia-mcp` reads the owner, repository, and token from the environment. They are not command-line arguments. A blank value counts as unset.

| Setting | Environment variable |
|---|---|
| Owner | `GIADB_OWNER` |
| Repository | `GIADB_REPOSITORY` |
| Token | `GIADB_TOKEN`, or `GITHUB_TOKEN` when `GIADB_TOKEN` is unset |

```sh
export GIADB_OWNER=anwerj
export GIADB_REPOSITORY=gia-db-example-store
export GIADB_TOKEN=github_pat_...
gia-mcp
```

`GIADB_REPOSITORY` is the repository name, `gia-db-example-store`, without the owner.

The Go SDK takes the same three values:

```go
client, err := gia.NewClient(gia.Options{
    Owner:      "anwerj",
    Repository: "gia-db-example-store",
    Token:      os.Getenv("GIADB_TOKEN"),
})
```

A full call sequence is in [`go/README.md`](go/README.md). Server options, transports, and tool names are in [`mcp/README.md`](mcp/README.md).

An MCP client starts `gia-mcp` and passes the same variables. This Cursor configuration is one example:

```json
{
  "mcpServers": {
    "gia-db": {
      "command": "gia-mcp",
      "env": {
        "GIADB_OWNER": "anwerj",
        "GIADB_REPOSITORY": "gia-db-example-store",
        "GIADB_TOKEN": "github_pat_..."
      }
    }
  }
}
```

Replace `command` with the path to the built `gia-mcp` binary when it is not on `PATH`. Build steps are in [`mcp/README.md`](mcp/README.md).

### Check the connection

Create one resource. A new open issue appears in the selected repository. The issue number is the resource ID. A comment on that issue is a section. Closing the issue forgets the resource; the issue and its comments stay in GitHub.
