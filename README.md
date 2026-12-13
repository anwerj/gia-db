# GiaDB

## Everything you need from a database.

Free. Zero infrastructure. Built-in access control. Audit history. Secure. Built-in admin UI. Hosted on GitHub's infrastructure.

**Up and running in 5 minutes.**

GiaDB (GitHub Issues As Database) is a lightweight database abstraction that uses GitHub Issues for storage and the GitHub API for access and queries.

**Your data. Your GitHub. Zero database infrastructure.**

<p align="center">
  <img src="assets/gia-neon-large.png" alt="GiaDB" width="280">
</p>


## Why?

Most small projects don't need another database to operate. Agent skills, personal knowledge, reusable instructions, and small collections of structured data often need something much simpler.

Yet even a small database usually means provisioning storage, managing backups, setting up authentication, and building an interface to inspect and edit the data.

**GiaDB takes a different approach: use what GitHub already gives us.**

- **No database to host.** GitHub provides the persistence; applications access the data through its APIs.
- **No separate admin UI to build.** Issues, labels, comments, and history are already available through GitHub's familiar interface.
- **Access control included.** Use GitHub's repository visibility and permission model to control access.
- **Low operational overhead.** The core design requires no dedicated database server, cache, search cluster, or background worker.
- **Human-readable by default.** Inspect, edit, discuss, and audit resources directly on GitHub.
- **Cheap to experiment with.** Start with an existing GitHub account and repository instead of provisioning a separate database service. Applicable GitHub limits and usage policies still apply.

## How it works

A repository scopes the database. **Resources are stored in GitHub Issues and accessed through GitHub APIs—not through Git, commits, or repository files.**

Every non-pull-request issue in the repository is a GiaDB resource. Labels are optional metadata. The SDK passes issue and comment bodies through unchanged, without injecting GiaDB metadata or rewriting content.

| GitHub | GiaDB |
|---|---|
| Repository | Database location |
| Issue | Resource / record |
| Issue number | Resource ID |
| Title | Resource name |
| Labels | Optional metadata |
| Body | Main content |
| Comments | Sections or additional information |
| Open / closed | Active / forgotten |

Labels are the recommended search keys. Put the words you expect to query — topic, kind, owner, status — in labels, and keep the body as the content. `List` can require every supplied label to be present. `title_match` searches titles; `text_match` searches titles, bodies, and comments through GitHub Search. Search does not promise exact or immediate results.

GiaDB defines the semantics. Implementations use GitHub APIs to work with the data.

`db/SPEC.md` and the versioned contract under `db/contract/` are the contract. SDK behavior follows that contract; an implementation does not define a second one.

## Repository

| Path | What it is |
|---|---|
| [`db/`](db/) | Specification, conformance assets, and validation tools |
| [`go/`](go/) | Go SDK, module `github.com/anwerj/gia-db/go` |
| [`mcp/`](mcp/) | Go MCP adapter, command `gia-mcp` |
| [`CONSTITUTION.md`](CONSTITUTION.md) | Repository policy for maintainers and coding agents |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Local checks and review expectations |
| [`RELEASING.md`](RELEASING.md) | Component tags and release rules |
| [`INTEGRATIONS.md`](INTEGRATIONS.md) | Connect a GitHub repository as the database |

Python and TypeScript are planned and are not implemented here. The MCP adapter is the Go command in [`mcp/`](mcp/).

## What is it for?

GiaDB is designed for small, resource-oriented workloads where simplicity and human visibility matter more than raw performance.

Examples include:

- Agent skills, personas, and reusable instructions
- Personal knowledge and learning notes
- Shared context across AI tools
- Small internal registries and catalogs
- Lightweight structured data that humans should be able to inspect

Imagine giving Cursor, Claude, OpenCode, and other tools access to the same collection of skills and working preferences—without running another database just to store them.

That's the kind of problem GiaDB is meant to explore.

## Install

**Go SDK** (requires Go 1.26 or later):

```sh
go get github.com/anwerj/gia-db/go@v0.0.1
```

**MCP adapter (`gia-mcp`)**:

```sh
go install github.com/anwerj/gia-db/mcp@v0.0.1
```

Or download a prebuilt binary (`linux`, `darwin`, `windows` for `amd64` and `arm64`) and `SHA256SUMS` from the [`mcp/v0.0.1` release](https://github.com/anwerj/gia-db/releases/tag/mcp/v0.0.1).

## Connect a GitHub repository

A GitHub repository is the database. Create one for this data, with Issues enabled, then give GiaDB a token that can read and write issues in that repository.

Every non-pull-request issue in the repository is a GiaDB resource, so keep this repository for GiaDB records.

1. Create the repository. To see a live public database first, browse [`anwerj/gia-db-example-store`](https://github.com/anwerj/gia-db-example-store/issues).
2. Create a [fine-grained personal access token](https://github.com/settings/personal-access-tokens/new). Set the resource owner to the account that owns the repository, choose **Only select repositories**, and select that repository.
3. Grant **Issues: Read and write**. Leave **Metadata** at **Read-only**. GitHub requires Metadata.
4. Copy the token when GitHub shows it, and keep it outside the repository.

`gia-mcp` reads the connection from the environment. `GIADB_TOKEN` is preferred; `GITHUB_TOKEN` is used when `GIADB_TOKEN` is unset.

```sh
export GIADB_OWNER=anwerj
export GIADB_REPOSITORY=gia-db-example-store
export GIADB_TOKEN=github_pat_...
```

The Go SDK takes the same three values as `Owner`, `Repository`, and `Token`. Field-by-field setup, the token screenshots, and an MCP client example are in [`INTEGRATIONS.md`](INTEGRATIONS.md).

## Use cases

Because labels are optional caller-chosen metadata and issue/comment bodies are stored unchanged, the same small API supports several patterns.

### 1. Shared AI agent skills and preferences (MCP)

Keep reusable instructions, personas, and coding preferences in one private repository, then point Cursor, Claude, OpenCode, or any other MCP client at `gia-mcp`:

```json
{
  "mcpServers": {
    "gia-db": {
      "command": "gia-mcp",
      "env": {
        "GIADB_OWNER": "your-user",
        "GIADB_REPOSITORY": "agent-skills",
        "GIADB_TOKEN": "github_pat_..."
      }
    }
  }
}
```

Use caller-chosen labels as query keys (for example `kind/skill`, `topic/go`, `scope/global`), and keep the instruction text in the body:

- Save a skill with `create_resource` (`title`, `body`, `labels: ["kind/skill", "topic/go"]`).
- Load matching skills in any tool with `list_resources` (`state: "active"`, `labels: ["kind/skill", "topic/go"]`).
- Append lessons learned without rewriting the original skill via `new_section`, and read them back with `list_sections`.

You can review, edit, or share access to those skills directly in GitHub's Issues UI.

### 2. Multi-facet catalog and search (live example)

[`anwerj/gia-db-example-store`](https://github.com/anwerj/gia-db-example-store/issues) is a public GiaDB repository containing a 25-record animal catalog (#3–#27) tagged with caller-chosen facet labels such as `gia/animal`, `gia/habitat/land`, `gia/habitat/water`, `gia/habitat/air`, `gia/diet/herbivore`, `gia/diet/carnivore`, and `gia/diet/omnivore`.

Because `List` requires every supplied label to be present, combining labels works like a multi-facet filter—and `TextMatch` searches across titles, bodies, and comments:

```go
ctx := context.Background()

client, err := gia.NewClient(gia.Options{
    Owner:      "anwerj",
    Repository: "gia-db-example-store",
    Token:      os.Getenv("GIADB_TOKEN"),
})
if err != nil {
    log.Fatal(err)
}

// Multi-label intersection: animals living in BOTH land and water
// (matches Emperor penguin, Nile crocodile, American bullfrog).
amphibious, err := client.List(ctx, gia.ListOptions{
    State:     gia.StateFilterActive,
    AllLabels: []string{"gia/animal", "gia/habitat/land", "gia/habitat/water"},
})
if err != nil {
    log.Fatal(err)
}

// Full-text search across titles, bodies, and comments
// (matches Green sea turtle and West Indian manatee).
seagrassEaters, err := client.List(ctx, gia.ListOptions{
    State:     gia.StateFilterActive,
    TextMatch: "seagrass",
})
if err != nil {
    log.Fatal(err)
}
```

### 3. Personal knowledge base and evolving notes

Use one issue per note or topic, and treat comments as append-only dated entries:

- Store the core summary in the resource body (`create_resource` / `Create`).
- Append follow-ups, links, or meeting notes as sections (`new_section` / `NewSection`), then page through them with `list_sections` / `ListSections`.
- Search across everything with `text_match` / `TextMatch`, or filter titles with `title_match` / `TitleMatch`.
- Retire outdated notes with `forget_resource` / `Forget` (closes the issue without deleting history) and restore them later with `reopen_resource` / `Reopen`.

### 4. Lightweight internal registry or structured config store

Because the SDK passes issue and comment bodies through unchanged—without injecting metadata or rewriting whitespace—you can store JSON, YAML, or TOML directly in the body and parse it as-is.

For small registries polled by a CLI or service, pass the previous `ETag` to `Get` for conditional reads:

```go
res, _, err := client.Get(ctx, resourceID, gia.GetOptions{
    IfNoneMatch: lastETag,
})
if gia.IsCode(err, gia.CodeNotModified) {
    // Unchanged since last fetch; reuse cached payload.
} else if err != nil {
    log.Fatal(err)
} else {
    lastETag = res.ETag
    // Parse res.Body (exact caller-stored JSON, YAML, or Markdown).
}
```

Repository visibility, GitHub team permissions, and issue edit history act as your access control and audit log.

## API at a glance

GiaDB is defined by a language-neutral specification. The goal is for different implementations to follow the same contract.

- **Go:** [`go/`](go/) — implemented. Module path `github.com/anwerj/gia-db/go`.
- **MCP:** [`mcp/`](mcp/) — implemented. Command `gia-mcp`. It adapts the Go SDK and does not define GiaDB semantics.
- **Python:** `gia-py` — planned, not implemented
- **TypeScript:** `gia-ts` — planned, not implemented

The following is illustrative pseudocode, not a language-specific API signature.

```text
db = GiaDB(repository, credentials)

resource = db.Create(title, body, labels?)
resource = db.Get(id)
resource = db.Update(id, fields)

page = db.List(filters, pageSize, continuationToken?)

section = db.NewSection(resourceID, body)
page = db.ListSections(resourceID, pageSize, continuationToken?)

db.Forget(id)
db.Reopen(id)
```

## What it isn't

GiaDB is **not a general-purpose database** and isn't intended to replace PostgreSQL, MySQL, DynamoDB, or similar systems.

GitHub API latency, rate limits, search behavior, and concurrency constraints are real. GiaDB deliberately accepts these trade-offs for workloads where they are reasonable.

No SQL compatibility, high-throughput guarantees, or ACID transactions are implied.

## Status and future scope

GiaDB starts with a small set of operations over GitHub Issues. Future extensions may expose additional native GitHub capabilities without introducing a separate data model or infrastructure.

Planned extensions include:

- **Issue relationships:** Create, list, and remove relationships between issues, supporting the relationship types exposed by GitHub.
- **Additional SDKs:** Implement the specification in more languages while keeping behavior consistent across implementations.

These are planned extensions, not part of the current core API unless explicitly defined by the specification.

GiaDB will remain a thin interface over GitHub. Future additions should preserve caller-supplied issue and comment bodies, avoid unnecessary abstractions, and rely on native GitHub capabilities wherever possible.

---

[Explore the repository](https://github.com/anwerj/gia-db) · [Open an issue](https://github.com/anwerj/gia-db/issues)