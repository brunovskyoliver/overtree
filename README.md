# Overtree

A self-hosted LaTeX editor in the spirit of Overleaf. Write LaTeX with other people in real time, compile to PDF in a sandboxed TeX Live container, and keep everything on your own server.

- Projects dashboard with templates (blank, article, report, beamer, letter) and zip import
- Live collaboration with named cursors, offline edits that merge on reconnect; a collaborator's avatar takes you to their cursor or their latest changes
- Sharing with Owner, Editor and Reader roles, by email or link, and per file or folder
- CodeMirror editor with tabs and LaTeX autocomplete (commands, environments, labels, citations, files), plus suggestions as you type from your document's own patterns
- Plain-language compile errors with one-click fixes for the common ones
- PDF preview with SyncTeX jumps in both directions
- Full history: browse versions, diff, label, restore a file or the whole project
- Optional two-way sync with a GitHub repository
- Add references from a DOI, an arXiv id or your Zotero library, without writing BibTeX by hand
- An MCP server at `/mcp`, so Claude Code and Codex can read, edit and compile your projects with a personal access token

## Install

You need Docker with Compose and a free [Clerk](https://clerk.com) account for sign-in.

**1. Get the code and the TeX image**

```sh
git clone <this repository> overtree
cd overtree
docker pull texlive/texlive:latest-medium   # about 1 GB, pulled once
```

The medium image covers common documents. For packages it lacks (extra fonts, less common packages, language packs and so on), use the full TeX Live image instead. That's what the main Overtree server runs:

```sh
docker pull texlive/texlive:latest-full     # several GB
```

and add `TEXLIVE_IMAGE=texlive/texlive:latest-full` to `.env` in step 3. Compose passes it to the app and pre-pulls it on `up`.

**2. Create a Clerk application**

1. In the [Clerk dashboard](https://dashboard.clerk.com), create an application. A development instance is fine for a private server.
2. Under Configure, User & authentication: turn on email sign-in with both the verification code and password. Add Google under SSO connections if you want it.
3. Under API keys, copy the publishable key (`pk_...`) and the secret key (`sk_...`).

**3. Write a `.env` file** next to `compose.yaml` (it is gitignored):

```sh
PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
ADMIN_EMAILS=you@example.org
```

**4. Start it**

```sh
docker compose up -d --build   # http://127.0.0.1:3000
```

Sign in. The first account becomes the site admin. Data lives in the `overtree-data` volume and survives `docker compose down`.

**Linux hosts:** the app starts compile containers through the Docker socket, which on Linux usually belongs to the `docker` group. Add `DOCKER_GID=$(stat -c %g /var/run/docker.sock)` to `.env`. Docker Desktop and OrbStack work with the default.

**Behind a domain:** the port is bound to `127.0.0.1` only. Put a TLS proxy in front and add `ORIGIN: https://tex.example.org` (or `PROTOCOL_HEADER: x-forwarded-proto`) to the app's `environment` in `compose.yaml`. Without it, uploads and deletes fail SvelteKit's same-origin check. For a production Clerk instance, add your domain in Clerk and follow its DNS steps.

> The Docker socket gives the app control of the host's Docker, which is root-equivalent. The app code is trusted; user LaTeX only runs inside locked-down job containers with no network, a read-only root, a non-root user and memory, CPU and time limits.

## How it works

```mermaid
flowchart LR
    Browser -- "HTTP pages and API" --> App
    Browser -- "WebSocket (Yjs)" --> App
    Browser -- "sign-in" --> Clerk
    App["Overtree server<br/>SvelteKit + Hocuspocus"] -- "verify sessions" --> Clerk
    App --> DB[("SQLite<br/>overtree.db")]
    App -- "project tar in, PDF and log out" --> Job["TeX Live container<br/>(one per compile)"]
    App -. "optional sync" .-> GitHub
```

Text files are Yjs documents served over Hocuspocus, so every keystroke reaches collaborators directly and is stored in SQLite. A compile streams the project into a fresh container and gets the PDF back, so the app and the job share no files. Roles are checked on the server for every route and socket; non-members get a 404.

## Data model

All state is in one SQLite file. The main tables:

```mermaid
erDiagram
    users ||--o{ projects : owns
    users ||--o{ memberships : has
    projects ||--o{ memberships : has
    projects ||--o{ invites : "pending for"
    projects ||--o{ files : contains
    files ||--o{ files : "parent of"
    files ||--o{ overrides : "per-file role"
    users ||--o{ overrides : gets
    projects ||--o{ history_log : records
    projects ||--o{ versions : groups
    versions ||--o{ version_labels : named
    users ||--o| github_accounts : connects
    users ||--o| zotero_accounts : connects
    projects ||--o| github_links : "syncs with"
    projects ||--o{ github_runs : logs

    users {
        text id PK "Clerk user id"
        text email
        text role "admin or user"
        bool disabled
    }
    projects {
        text id PK
        text title
        text owner_id FK
        text main_file_id
        text link_token "null when link sharing is off"
    }
    files {
        text id PK "also the Yjs document name"
        text project_id FK
        text parent_id FK
        text name
        text kind
    }
    memberships {
        text project_id PK
        text user_id PK
        text role "editor or reader"
        bool via_link
    }
    invites {
        text project_id PK
        text email PK
        text role
    }
    overrides {
        text project_id PK
        text user_id PK
        text file_id PK
        text role
    }
    history_log {
        int id PK
        text project_id FK
        text doc_name
        text user_id FK
        blob update "Yjs update or tree change"
    }
    versions {
        int id PK
        text project_id FK
        text kind "edit, compile, restore, github"
        int watermark "last history_log id covered"
    }
    version_labels {
        int id PK
        int version_id FK
        text name
    }
    github_links {
        text project_id PK
        text repo
        text branch
        text status
    }
```

Besides these, `documents` and `updates` hold the live Yjs state, `settings` holds the sign-up policy, `compile_settings` the compiler per project, `github_accounts` / `github_runs` the encrypted GitHub tokens and the sync log, and `zotero_accounts` each user's encrypted Zotero key. The schema is in `src/lib/server/schema.ts`.

## Using it

### Roles and sharing

| Role | Can |
| --- | --- |
| Owner | Everything, including sharing, per-file permissions, transferring ownership and deleting. One per project. |
| Editor | Edit files and the tree, set the main document and compiler, compile, download. |
| Reader | Read files, compile, download the PDF and zip, duplicate the project. |

- **Share** (owner): invite by email. Someone without an account gets a pending invite that becomes access when they sign up.
- **Link sharing**: a link with Editor or Reader access. Opening it still needs sign-in. Resetting or turning off the link removes everyone who joined only through it.
- **Per-file permissions**: give one collaborator a different role on a file or folder. The nearest override up the folder chain wins.

Access changes apply within seconds, without a reload.

### Admin

Site admins get an Admin page (`/admin`) to promote, demote and disable users, delete projects, and set the sign-up policy. **Invite-only** (the default) admits the first user, `ADMIN_EMAILS`, people with a pending invite and an allowlist of emails or `@domains`. **Open** admits anyone with a Clerk account.

### Files and compile

The sidebar holds the file tree and an outline. Upload files or whole folders (with their subfolders), or drag either in from the desktop, and download the whole project as a zip. Junk like `.DS_Store` and `.git` is left out. A zip uploaded on the dashboard becomes a new project; its main document is the root `main.tex`, else the shallowest `.tex` with `\documentclass`.

Compiling runs `latexmk` (with bibtex or biber as needed). Clicking a log entry opens the file at that line. Errors are explained in plain language, and the common ones (a missing `\usepackage`, a misspelt command, environment, package or file name, a mismatched `\end`) have a fix button, in the log entry and in the error's tooltip in the editor; what it changed blinks, and Ctrl/Cmd+Z takes it back. Ctrl/Cmd+Alt+J jumps from the cursor to the PDF; double-clicking a word in the PDF jumps back to it in the source.

While you type, gray suggestions continue patterns from your own document: the next `&` and then `\\` of a table row, the line that followed the same line earlier (a figure block, for instance), or the rest of a command typed before. Tab accepts and Escape dismisses. They are worked out in your browser from the open file and send nothing anywhere. Turn them off with "Suggestions while typing" in the editor settings.

Misspelt English words get a red wavy underline; hover one for suggestions or "Add to dictionary" (kept in your browser). Only prose is checked, not commands, math, comments, labels or file names, against a US or British English dictionary depending on babel or polyglossia (US when none is set). Documents in other languages keep the browser's own spell check. "Check spelling" in the editor settings turns it off. The Layout menu switches between side-by-side, editor only, PDF only and a separate PDF window.

Appearance (Dark, Light or System) is in the account menu and in the editor settings ("Aa" in the toolbar), next to font size and spelling. These settings are saved per browser. The PDF toolbar's "Dark pages" toggle works separately in either appearance.

### History

Every edit and tree change is logged with its author and grouped into versions: after 5 minutes of quiet, after 30 minutes of continuous editing, or on compile. Open History in the top bar to browse versions, compare with the current state, label a version, download it as a zip, or restore a file or the whole project. A restore is a new edit; it never rewrites history.

### GitHub sync

Optional. A project can sync both ways with one branch of a GitHub repository. Overtree pulls on open and every 2 minutes while open, and pushes one commit after everyone has closed the project (or on Push now). Commits are never force-pushed, and each collaborator gets a `Co-authored-by` trailer with their Overtree email, so those emails become visible to anyone who can read the repository. Build files, `.github/` and PDFs compiled from a `.tex` of the same name are skipped by default.

To turn it on, create a GitHub App (Settings, Developer settings, GitHub Apps):

1. Homepage URL: your Overtree URL. Callback URL and Setup URL: `<overtree>/api/github/callback`.
2. Tick "Request user authorization (OAuth) during installation" and "Redirect on update". Keep token expiry on.
3. Webhook: untick Active. Overtree polls, so GitHub needs no access to your server.
4. Repository permissions: Contents read and write, Metadata read-only. Nothing else.
5. Create it, then generate a client secret and a private key.

Set all five `GITHUB_APP_*` variables below and restart. In a project, the owner opens GitHub in the top bar and connects a repository.

### References

The book button in the editor toolbar, or "Add reference…" at the end of the `\cite{` suggestions, opens **Add reference**. Paste a DOI (`10.1145/…` or a doi.org link) or an arXiv id or link and Overtree fetches the BibTeX entry: from doi.org for DOIs, from the arXiv API for preprints. Check the entry, change its key if you like (the default is author, year and first title word, like `smith2021deep`) and add it to a `.bib` file. The default file is the one the main document loads with `\bibliography` or `\addbibresource`; if that file doesn't exist yet, or there is no `.bib` at all, Overtree creates it (`references.bib` next to the main document). A paper already in the project, matched by DOI, arXiv id or title and year, isn't added twice: you get its existing key. The entry is an ordinary edit, so collaborators see it at once and it shows in history. Ticking "Also insert \cite" cites it at the cursor.

The Zotero tab searches your own Zotero library. Connect it once with your user ID and a private API key from [zotero.org/settings/keys](https://www.zotero.org/settings/keys) (read-only library access is enough). The key is stored encrypted on the server, never sent back to the browser, and deleted when you disconnect. Pick any number of items and add them the same way.

Readers can't add references. The server only talks to doi.org (and the Crossref, DataCite and mEDRA services it redirects to), the arXiv API and the Zotero API, with an 8-second limit and a 2 MB cap per answer. The Zotero key is encrypted with a random secret that Overtree creates in the data directory (`secret.key`); keep it with the database in backups, or users reconnect Zotero after a restore.

### Connect coding agents (MCP)

Overtree serves the [Model Context Protocol](https://modelcontextprotocol.io) over HTTP at `/mcp`. A coding agent such as Claude Code or Codex can then list your projects, read and change files and compile, as you.

To connect one, open **Agent access** in the top bar of the projects page (or "Connect an agent…" in a project's row menu). Give the token a name, pick All my projects or a single project, and create it. The token is shown once, with setup commands for both clients filled in; copy it before closing the dialog. Overtree stores only a hash of it.

A token acts as you, with your own role in each project: it can't edit a project where you are a reader. A token for one project sees only that project. Each account can have 20 tokens. Revoke a token in the same dialog to cut access at once; deleting a project removes the tokens scoped to it.

Claude Code:

```sh
claude mcp add --transport http --scope user overtree https://tex.example.org/mcp \
  --header "Authorization: Bearer otk_..."
```

Codex reads the token from an environment variable. Put the `export` line in your shell profile (`~/.zshrc` or similar):

```sh
export OVERTREE_TOKEN=otk_...
codex mcp add overtree --url https://tex.example.org/mcp --bearer-token-env-var OVERTREE_TOKEN
```

The `codex mcp add` command writes this to `~/.codex/config.toml`, which you can also add by hand:

```toml
[mcp_servers.overtree]
url = "https://tex.example.org/mcp"
bearer_token_env_var = "OVERTREE_TOKEN"
```

Codex asks before each tool that changes something. To let it edit without asking (needed for `codex exec`, which can't ask), add `default_tools_approval_mode = "approve"` to that block.

The tools are `list_projects`, `create_project`, `list_files`, `read_file`, `write_file`, `edit_file`, `upload_file`, `delete_file`, `move_file`, `set_main_file`, `search`, `github_ignore` and `compile`. `upload_file` uploads binary files such as images or PDFs from base64 bytes. `github_ignore` (owner only) reads or replaces a GitHub-linked project’s “Not pulled from GitHub” patterns, so an agent can hide repo folders such as code projects without deleting them on GitHub.

Behind a TLS proxy, `/mcp` needs the same `ORIGIN` (or `PROTOCOL_HEADER`) setting as the rest of the app, and agents must use the `https://` URL.

## Configuration

Only the two Clerk keys are required. Docker Compose passes the Clerk, admin, port, compile, upload, GitHub App and reference lookup variables from `.env`; the others (`ORIGIN`, `PROTOCOL_HEADER`, `HISTORY_*`, `GITHUB_API_URL`) go in the app's `environment` in `compose.yaml`.

| Variable | Default | Meaning |
| --- | --- | --- |
| `PUBLIC_CLERK_PUBLISHABLE_KEY` | required | Clerk publishable key. |
| `CLERK_SECRET_KEY` | required | Clerk secret key. |
| `CLERK_JWT_KEY` | unset | Clerk's JWT public key (PEM), so session checks need no network. |
| `ADMIN_EMAILS` | empty | Comma-separated emails that are always site admins. |
| `ORIGIN` / `PROTOCOL_HEADER` | unset | Set one when a TLS proxy sits in front. |
| `OVERTREE_BIND` | `127.0.0.1` | Host address the port is published on. `0.0.0.0` exposes it on the LAN. |
| `PORT` | `3000` | Host port. |
| `DATA_DIR` | `/data` in Docker, `./data` otherwise | Where `overtree.db` lives. |
| `DOCKER_GID` | `0` | Group that owns the Docker socket (compose only). |
| `TEXLIVE_IMAGE` | `texlive/texlive:latest-medium` | Image each compile runs in. Use `texlive/texlive:latest-full` for every TeX Live package. |
| `COMPILE_TIMEOUT_MS` | `20000` | Time limit per compile. |
| `COMPILE_MEMORY` | `512m` | Memory limit per compile. |
| `COMPILE_CPUS` | `1` | CPU limit per compile. |
| `UPLOAD_MAX_FILE_MB` | `50` | Largest uploaded file. |
| `IMPORT_MAX_MB` | `200` | Largest unpacked size of an imported zip. |
| `PROJECT_MAX_FILES` | `2000` | Most files and folders in a project. |
| `HISTORY_IDLE_MS` | `300000` | Pause that closes a history version. |
| `HISTORY_MAX_OPEN_MS` | `1800000` | Longest a version stays open while editing continues. |
| `HISTORY_SWEEP_MS` | `30000` | How often the server checks for versions to close. |
| `GITHUB_APP_ID` | unset | GitHub App ID. Unset turns GitHub sync off. |
| `GITHUB_APP_SLUG` | with the ID | The App's URL name (`github.com/apps/<slug>`). |
| `GITHUB_APP_CLIENT_ID` | with the ID | The App's client ID. |
| `GITHUB_APP_CLIENT_SECRET` | with the ID | The App's client secret. |
| `GITHUB_APP_PRIVATE_KEY` | with the ID | The App's private key PEM; one line with literal `\n` works. |
| `GITHUB_API_URL` / `GITHUB_URL` | GitHub.com | For GitHub Enterprise Server. |
| `DOI_URL` | `https://doi.org` | Where DOIs are looked up. Tests point it at a local fake. |
| `ARXIV_API_URL` | `https://export.arxiv.org/api/query` | The arXiv API. |
| `ZOTERO_API_URL` | `https://api.zotero.org` | The Zotero Web API. |

## Develop

Needs Node 24+, pnpm 10 and Docker (for compiles).

```sh
pnpm install
set -a; . ./.env; set +a      # load the Clerk keys into the shell
pnpm dev                      # http://localhost:5173
pnpm build && pnpm start      # production server without Docker
```

### Test

```sh
pnpm check                                             # svelte-check and TypeScript
pnpm test                                              # unit tests (sandbox tests need Docker and the TeX image)
pnpm exec playwright install chromium firefox webkit   # once
pnpm test:e2e                                          # end-to-end on three browsers
pnpm exec playwright test --project=clerk              # against a real Clerk dev instance (needs the keys)
```

Unit and e2e tests sign in through a test bypass instead of Clerk (`OVERTREE_TEST_AUTH=1`), so they run offline and can act as several users. The bypass is refused when `NODE_ENV=production`, which the Docker image sets. `scripts/compose-smoke.sh` builds the image and checks the signed-out behavior, including that the bypass can't be enabled.
