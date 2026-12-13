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

## Connect a GitHub repository

A GitHub repository is the database. Create one for this data, with Issues enabled, then give GiaDB a token that can read and write issues in that repository.

Every issue that is not a pull request is a resource, so keep this repository for GiaDB records.

1. Create the repository. The example in the screenshots is `anwerj/gia-db-example-store`.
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