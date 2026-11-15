# mAItion

![mAItion](https://github.com/WikiTeq/mAItion/blob/main/mAItion.png?raw=true)

mAItion is an all-in-one ready-to-use AI-powered tool that combines your existing knowledge with LLMs,
allowing you to chat, search and interact with your data through a slick chat interface. With mAItion
you can aggregate all your knowledge from many sources using Connectors into a central place and
interact with your knowledge with ease!

📚 **Documentation:** [docs.maition.com](https://docs.maition.com/)

## ✨ Features

* Support for both local and remote LLMs for embedding and inference
* Asynchronous data ingestion with deduplication and per-source configurable schedules
* Data ingestion from S3 buckets with Everything-to-Markdown conversion via [MarkItDown](https://github.com/microsoft/markitdown)
* Data ingestion from MediaWiki with Wiki-to-Markdown conversion via [html2text](https://github.com/Alir3z4/html2text)
* SerpAPI search query results ingestion from Google Search results with customizable queries
* Database ingestion from MySQL and PostgreSQL via arbitrary SQL SELECT queries
* Flexible configuration supporting an arbitrary number of connectors
* Built with extensibility in mind, allowing for custom connectors addition with ease
* MCP servers support (stdio, streamable http)
* Web-search support (through external services and via on-premise services)
* In-place chat with uploaded documents and images (for multi-modal LLMs)
* Code execution and Code interpreter
* Text-to-Speech and Speech-to-Text capabilities
* Image generator (requires model supporting image generation)
* Flexible automation capabilities through Functions and Pipelines
* Multi-user setup with fine-grained groups and permissions
* Support for multiple customized configurations of LLM models

## ✨ Use-cases

* A single place to chat with your company knowledge that's scattered across many external systems
* A central space for looking up and refining your existing knowledge across many knowledge bases
* A tool to find secret knowledge that cannot be found any other way across your scattered data
* An entry-point into your on-premise hosted LLM models supporting evaluations and per-model settings

## 🌐 Connectors included

* S3 (any AWS compatible Object Storage including AWS, Contabo, B2, Cloudflare R2, OVH, etc)
* MediaWiki (all versions supported, both private and public wiki)
* SerpAPI
* Slack
* OneDrive for Business
* SharePoint
* GitHub (repository files and issues, PAT or GitHub App auth)
* Notion
* Dropbox (files and folders with flexible path, extension, and directory filters)
* Confluence (Cloud and Server/Data Center)
* BookStack
* Outlook (Microsoft 365 / Entra ID mailboxes via Microsoft Graph)
* GitHub (repository files and issues, PAT or GitHub App auth)
* GitLab (repository files and issues, supports GitLab.com and self-hosted)
* Trello (cards from configured boards or all boards, with optional comment ingestion)
* Database (MySQL + PostgreSQL via SQL SELECT query)
* Fireflies
* Wiki.js
* Bitbucket

## 🌐 Extra connectors

Over 100 extra connectors are available at request, including the most popular ones:

* Gmail
* Google Drive
* Jira
* Microsoft Teams
* Microsoft Office 365
* Box
* Trello
* Web scraper
* YouTube
* FTP
* SCP
* SSH
* and many more..

## Quick start

### Requirements

* Docker and Docker Compose
* OpenRouter or OpenAI API key (a free OpenRouter account works with the default configuration)
* S3 bucket

### Setup

* Create `.env.rag` file by copying `.env.rag.example` (see https://github.com/wikiteq/rag-of-all-trades for details)
    * Set `OPENROUTER_API_KEY`
    * Set `S3_ACCOUNT1_*` values to match your source S3 bucket with files
* Create `config.yaml` out of `config.yaml.example`
    * The default config works OK and is configured to:
        * Use a single S3 bucket as data source
        * Use `openai/gpt-oss-20b:free` [model](https://openrouter.ai/openai/gpt-oss-20b:free) for rephrase
        * Use local `sentence-transformers/all-mpnet-base-v2` [model](https://huggingface.co/sentence-transformers/all-mpnet-base-v2) for embeddings
        * You can change the values if necessary, refer to https://github.com/wikiteq/rag-of-all-trades for details
* Create `.env` file by copying `.env.openwebui.example`
    * Set `OPENAI_API_KEY`
    * Optionally set `OPENAI_DEFAULT_MODEL`

Start the stack by running `docker compose up -d`. Wait until all the services
become healthy. You can check health status by running `docker compose ps` and checking
the `STATUS` column of the services:

```bash
docker compose ps
NAME                                      IMAGE                                      COMMAND                  SERVICE     CREATED         STATUS                   PORTS
rag-of-all-trades-openwebui-api-1         ghcr.io/wikiteq/rag-of-all-trades:latest   "sh -c 'alembic upgr…"   api         4 minutes ago   Up 4 minutes (healthy)   8000/tcp
rag-of-all-trades-openwebui-openwebui-1   ghcr.io/open-webui/open-webui:0.6.5        "/custom-entrypoint.…"   openwebui   4 minutes ago   Up 4 minutes (healthy)   0.0.0.0:3000->8080/tcp, [::]:3000->8080/tcp
rag-of-all-trades-openwebui-postgres-1    ankane/pgvector:v0.5.1                     "docker-entrypoint.s…"   postgres    4 minutes ago   Up 4 minutes (healthy)   5432/tcp
rag-of-all-trades-openwebui-redis-1       redis:7                                    "docker-entrypoint.s…"   redis       4 minutes ago   Up 4 minutes (healthy)   6379/tcp
```

It takes up to a minute for the OpenWebUI to fully boot on cold start.

Once all the services are booted and report healthy status visit http://localhost:3000 and
login using Admin credentials. The credentials are defined in `X_WEBUI_ADMIN_EMAIL` and `X_WEBUI_ADMIN_PASS`
of the `.env` file. The default ones are:

* username: `admin@example123.com`
* password: `q1w2e3r4!`

If you did not change the `ENABLE_OPENAI_API` you will also have LLM provider
pre-configured with the values you have in the `.env` including the default chat model

Three components handle RAG service communication and web search integration:

- **Filter function** (`functions/function.py`) — intercepts every user message and injects ROAT context automatically. Enabled globally via Admin Panel → Functions.
- **Knowledge Base Search tool** (`tools/roat_retrieval.py`) — a Workspace Tool that lets the LLM decide when to query ROAT. Requires a model with native function calling support. Both are automatically provisioned on first boot.
- **Web Search Tool** (`tools/web_search.py`) — an optional Workspace Tool that lets the LLM search the web via the Tavily API. Enable with `TOOL_WEB_SEARCH_ENABLED=True` in `.env`, then either set `TOOL_WEB_SEARCH_API_KEY` to auto-configure the key on install, or set the `tavily_api_key` valve manually from Workspace → Tools.

## HTTPS with Caddy

mAItion serves all traffic — including static assets — through Open WebUI's Uvicorn server. For production deployments, adding Caddy as a caching reverse proxy provides automatic TLS certificate issuance via Let's Encrypt and speeds up static asset delivery. The `compose.caddy.yaml` overlay also starts a dedicated `redis-caddy` sidecar that Caddy uses as a cache backend: static assets (images, CSS, JS, fonts) are cached for one year with immutable headers, and `manifest.json` is cached for 24 hours. Dynamic chat and API requests bypass the cache entirely and are streamed directly to the browser.

### Requirements

- A public domain (A/AAAA record pointing to your server)
- Ports **80** and **443** open and publicly reachable (required for the Let's Encrypt HTTP-01 challenge). Set `CADDY_HTTP_PORT` / `CADDY_HTTPS_PORT` in `.env` if you need to publish Caddy on different host ports.

### Setup

1. Add the following to your `.env` file:

   ```bash
   DOMAIN=maition.example.com
   ACME_EMAIL=admin@example.com
   WEBUI_URL=https://maition.example.com
   ```

   Setting `DOMAIN` to an `http://` URL (e.g. `DOMAIN=http://localhost`) bypasses TLS termination entirely — Caddy will serve the app on plain HTTP. Use this only for local testing.

2. Start the stack with the Caddy overlay by setting `COMPOSE_FILE` so plain `docker compose` picks it up automatically:

   ```bash
   export COMPOSE_FILE=compose.yaml:compose.caddy.yaml
   docker compose up -d
   ```

   Or pass the overlay explicitly with `-f`:

   ```bash
   docker compose -f compose.yaml -f compose.caddy.yaml up -d
   ```

   Either way, the overlay clears OpenWebUI's host port binding so only Caddy is externally reachable. Caddy will automatically obtain and renew a TLS certificate, and HTTP requests are redirected to HTTPS automatically.

### Troubleshooting

- **Certificate not issued** — check that ports 80 and 443 are reachable from the public internet and your DNS record is pointing to this server. Run `docker compose logs caddy` to see the ACME challenge output.
- **Port 80/443 already in use** — another reverse proxy (Traefik, Nginx, etc.) is likely running on the host. Either stop it, or set `CADDY_HTTP_PORT`/`CADDY_HTTPS_PORT` in `.env` to publish Caddy on different host ports — note that Let's Encrypt's HTTP-01 challenge and normal HTTPS access require the public internet to reach ports 80/443, so this only works if you also forward those public ports to your chosen ones, or you're not relying on public TLS (e.g. local testing).

### Certificate persistence

TLS certificates are stored in the `caddy_data` Docker volume. They survive `docker compose down` but are removed by `docker compose down -v`. Do not use `-v` if you want to preserve certificates.

You can also reach mAItion from an MCP client (Claude Desktop, Codex CLI, and others) using [openwebui-mcp](https://github.com/vedmaka/openwebui-mcp), an MCP server that bridges MCP clients to mAItion's chat models. Run it with `uvx openwebui-mcp`, pointing `OPENWEBUI_BASE_URL` at your mAItion instance. Also set `OPENWEBUI_API_KEY` to your mAItion API key. See [MCP Client](https://docs.maition.com/features/mcp-client) for full setup instructions.

## Connectors configuration

The service supports multiple data sources, including multiple data sources of the same type, each with its own
ingestion schedule. The connectors to enable are defined via `config.yaml`, and their secrets are defined
in the `.env.rag` file.

### S3 Connector

The S3 connector ingests documents from an S3 bucket and converts them to Markdown format.
Each connector instance targets a single bucket. To ingest multiple buckets, define multiple
connector instances.

```yaml
# config.yaml

sources:
  - type: "s3" # must be s3
    name: "account1" # arbitrary name for the connector, will be stored in metadata
    config:
      endpoint: "${S3_ACCOUNT1_ENDPOINT}" # s3 endpoint
      access_key: "${S3_ACCOUNT1_ACCESS_KEY}" # s3 access key
      secret_key: "${S3_ACCOUNT1_SECRET_KEY}" # s3 secret key
      region: "${S3_ACCOUNT1_REGION}" # s3 region
      use_ssl: "${S3_ACCOUNT1_USE_SSL}" # use ssl for s3 connection, can be True or False
      bucket: "${S3_ACCOUNT1_BUCKET}" # bucket name
      schedules: "${S3_ACCOUNT1_SCHEDULES}" # ingestion interval in seconds i.e. 3600

  - type: "s3"
    name: "account2"
    config:
      ...

  - type: "s3"
    name: "account3"
    config:
      ...
```

```dotenv
# .env.rag

S3_ACCOUNT1_ENDPOINT=https://s3.amazonaws.com
S3_ACCOUNT1_ACCESS_KEY=xxx
S3_ACCOUNT1_SECRET_KEY=xxx
S3_ACCOUNT1_REGION=us-east-1
S3_ACCOUNT1_USE_SSL=True
S3_ACCOUNT1_BUCKET=my-bucket
S3_ACCOUNT1_SCHEDULES=3600
```

### MediaWiki Connector

The MediaWiki connector ingests documents from MediaWiki sites and converts them to Markdown format.
The connector has the following configuration options:

```yaml
# config.yaml

sources:
  - type: "mediawiki"
    name: "wiki1"
    config:
      host: "${MEDIAWIKI1_HOST}"
      path: "/w/"          # optional, default /w/
      scheme: "https"      # optional, default https
      page_limit: 500      # optional, max pages per namespace (default: unlimited)
      namespaces: "0,1"    # optional, comma-separated namespace IDs (default: content namespaces)
      filter_redirects: true  # optional, exclude redirect pages (default: true)
      username: "${MEDIAWIKI1_USERNAME}"  # optional, for private wikis
      password: "${MEDIAWIKI1_PASSWORD}"  # optional, for private wikis
      schedules: "${MEDIAWIKI1_SCHEDULES}"

  - type: "mediawiki"
    name: "wiki2"
    config:
      host: "${MEDIAWIKI2_HOST}"
      schedules: "${MEDIAWIKI2_SCHEDULES}"
```

```dotenv
# .env.rag

MEDIAWIKI1_HOST=wiki.example.org
MEDIAWIKI1_SCHEDULES=3600
# Only needed for private wikis requiring login:
#MEDIAWIKI1_USERNAME=your-bot-username
#MEDIAWIKI1_PASSWORD=your-bot-password
```

### SerpAPI Connector

The SerpAPI connector ingests documents from Google Search results and converts them to Markdown format.
The connector has the following configuration options:

```yaml
# config.yaml

sources:
  - type: "serpapi"
    name: "serp_ingestion1"
    config:
      api_key: "${SERPAPI1_KEY}"
      queries: "${SERPAPI1_QUERIES}"
      schedules: "${SERPAPI1_SCHEDULES}"

  - type: "serpapi"
    name: "serp_ingestion2"
    config:

  - type: "serpapi"
    name: "serp_ingestion3"
    config:
```

```dotenv
# .env.rag

SERPAPI1_KEY=xxxx
SERPAPI1_QUERIES=aaa
SERPAPI1_SCHEDULES=3600
```

### Web Connector

The Web connector ingests content from web pages. It supports two mutually exclusive modes:
- **URLs mode**: scrapes a fixed list of URLs
- **Sitemap mode**: discovers URLs from a `sitemap.xml` with optional `include_prefix` filter

```yaml
# config.yaml

sources:
  # URLs mode
  - type: "web"
    name: "web1"
    config:
      urls: "${WEB1_URLS}"
      html_to_text: true
      schedules: "${WEB1_SCHEDULES}"

  # Sitemap mode
  - type: "web"
    name: "web2"
    config:
      sitemap_url: "${WEB2_SITEMAP_URL}"
      include_prefix: "${WEB2_INCLUDE_PREFIX}"
      html_to_text: true
      schedules: "${WEB2_SCHEDULES}"
```

```dotenv
# .env.rag

WEB1_URLS=https://example.com/page1,https://example.com/page2
WEB1_SCHEDULES=60
WEB2_SITEMAP_URL=https://example.com/sitemap.xml
WEB2_INCLUDE_PREFIX=/blog/
WEB2_SCHEDULES=60
```

### Jira Connector

The Jira connector ingests issues from Jira Cloud or Jira Server/Data Center.
It supports two authentication modes: `basic` (email + API token) and `token` (Personal Access Token / PAT).

```yaml
# config.yaml

sources:
  - type: "jira"
    name: "jira1"
    config:
      server_url: "${JIRA1_SERVER_URL}"
      auth_type: "basic"        # "basic" (email + API token) or "token" (PAT)
      email: "${JIRA1_EMAIL}"   # required when auth_type is "basic"
      api_token: "${JIRA1_API_TOKEN}"
      jql: "${JIRA1_JQL}"       # JQL query to select issues
      max_results: 50
      load_comments: false
      max_comments: 10
      schedules: "${JIRA1_SCHEDULES}"
```

```dotenv
# .env.rag

JIRA1_SERVER_URL=https://your-org.atlassian.net
JIRA1_EMAIL=your-email@example.com
JIRA1_API_TOKEN=your-api-token
JIRA1_JQL=project = MYPROJECT ORDER BY updated DESC
JIRA1_SCHEDULES=3600
```

### Box Connector

The Box connector ingests files from Box cloud storage using the [LlamaIndex Box reader](https://llamahub.ai/l/readers/llama-index-readers-box).
It supports CCG and JWT authentication, folder-based ingestion, file-ID-based ingestion, full-text content search, and metadata-based search.
One or more ingestion modes can be combined in a single source.

**Ingestion modes** (at least one required):

| Mode | Config keys |
|---|---|
| Folder | `folder_id`, `is_recursive` |
| File IDs | `file_ids` |
| Content search | `search_query`, `search_file_extensions`, `search_ancestor_folder_ids` |
| Metadata search | `metadata_template`, `metadata_ancestor_folder_id`, `metadata_query`, `metadata_query_params` |

**CCG auth (default)** — Client Credentials Grant, enterprise or user-level:

```yaml
# config.yaml

sources:
  - type: "box"
    name: "box1"
    config:
      box_client_id: "${BOX1_CLIENT_ID}"
      box_client_secret: "${BOX1_CLIENT_SECRET}"
      box_enterprise_id: "${BOX1_ENTERPRISE_ID}"  # required
      # box_user_id: "${BOX1_USER_ID}"            # optional: act as a specific user
      folder_id: "0"       # ingest root folder
      is_recursive: true   # optional, default false
      schedules: "${BOX1_SCHEDULES}"
```

```dotenv
# .env.rag

BOX1_CLIENT_ID=your-box-app-client-id
BOX1_CLIENT_SECRET=your-box-app-client-secret
BOX1_ENTERPRISE_ID=your-box-enterprise-id
BOX1_SCHEDULES=3600
```

**JWT auth** — for server-side authentication with a private key:

```yaml
# config.yaml

sources:
  - type: "box"
    name: "box2"
    config:
      box_client_id: "${BOX2_CLIENT_ID}"
      box_client_secret: "${BOX2_CLIENT_SECRET}"
      auth_type: "jwt"
      box_jwt_key_id: "${BOX2_JWT_KEY_ID}"
      box_private_key: "${BOX2_PRIVATE_KEY}"
      box_private_key_passphrase: "${BOX2_PRIVATE_KEY_PASSPHRASE}"
      box_enterprise_id: "${BOX2_ENTERPRISE_ID}"  # optional for JWT
      file_ids: "${BOX2_FILE_IDS}"
      schedules: "${BOX2_SCHEDULES}"
```

```dotenv
# .env.rag

BOX2_CLIENT_ID=your-box-app-client-id2
BOX2_CLIENT_SECRET=your-box-app-client-secret2
BOX2_ENTERPRISE_ID=your-box-enterprise-id2
BOX2_JWT_KEY_ID=your-jwt-public-key-id
BOX2_PRIVATE_KEY=-----BEGIN RSA PRIVATE KEY-----\n...\n-----END RSA PRIVATE KEY-----
BOX2_PRIVATE_KEY_PASSPHRASE=your-passphrase
BOX2_FILE_IDS=123,456
BOX2_SCHEDULES=3600
```

### Pipedrive Connector

The Pipedrive connector ingests CRM records from Pipedrive via the REST API v1. Supports activities, deals, notes, organizations, persons, products, projects, leads, tasks, and mails.

```yaml
# config.yaml

sources:
  - type: "pipedrive"
    name: "pipedrive1"
    config:
      api_token: "${PIPEDRIVE1_API_TOKEN}"
      load_types:           # optional, default: all entity types
        - deals
        - notes
        - persons
        - mails
      max_items: 500        # optional, per-entity limit (default: unlimited)
      max_retries: 3        # optional, retry attempts on failure (default: 3)
      filter_mail_folders:  # optional, default: [inbox]
        - inbox
        - sent
      schedules: "${PIPEDRIVE1_SCHEDULES}"

  - type: "pipedrive"
    name: "pipedrive2"
    config:
      api_token: "${PIPEDRIVE2_API_TOKEN}"
      schedules: "${PIPEDRIVE2_SCHEDULES}"
```

```dotenv
# .env.rag

PIPEDRIVE1_API_TOKEN=your-pipedrive-api-token
PIPEDRIVE1_SCHEDULES=3600
PIPEDRIVE2_API_TOKEN=your-second-pipedrive-api-token
PIPEDRIVE2_SCHEDULES=3600
```

### Slack Connector

The Slack connector ingests messages from Slack channels. Each message and each thread reply becomes a separate document in the vector store.

Channels can be specified directly by ID or resolved dynamically via name patterns or regex.

Authentication requires a Slack bot token with the following scopes: `channels:history`, `groups:history`, `channels:read`, `groups:read`, `users:read`. Invite the bot to each target channel (`/invite @YourBot`).

```yaml
# config.yaml

sources:
  - type: "slack"
    name: "slack1"
    config:
      token: "${SLACK1_TOKEN}"
      channel_ids: "${SLACK1_CHANNEL_IDS}"          # comma-separated channel IDs (mutually exclusive with channel_patterns)
      # channel_patterns: "${SLACK1_CHANNEL_PATTERNS}" # channel name patterns or regex (mutually exclusive with channel_ids)
      # channel_types: "public_channel,private_channel"  # optional, used with channel_patterns
      # earliest_date: "2024-01-01"                 # optional: fetch messages from this date
      # latest_date: "2025-01-01"                   # optional: fetch messages up to this date
      schedules: "${SLACK1_SCHEDULES}"
```

```dotenv
# .env.rag

SLACK1_TOKEN=xoxb-your-bot-token
SLACK1_CHANNEL_IDS=C1234567890,C0987654321
SLACK1_CHANNEL_PATTERNS=general,^dev.*
SLACK1_SCHEDULES=3600
```

### Notion Connector

The Notion connector ingests pages from a Notion workspace. Each page becomes a separate document in the vector store.

Three modes are supported: explicit `page_ids`, `database_ids`, or load-all (when neither is set — fetches all pages the integration has access to).

```yaml
# config.yaml

sources:
  - type: "notion"
    name: "notion1"
    config:
      integration_token: "${NOTION1_INTEGRATION_TOKEN}"  # Notion integration token (secret_...)
      page_ids: "${NOTION1_PAGE_IDS}"                    # optional: comma-separated page IDs
      database_ids: "${NOTION1_DATABASE_IDS}"            # optional: comma-separated database IDs
      request_delay: 0.3                                 # optional: delay between API calls in seconds
      schedules: "${NOTION1_SCHEDULES}"
```

```dotenv
# .env.rag

NOTION1_INTEGRATION_TOKEN=secret_your-notion-integration-token
NOTION1_PAGE_IDS=page-id-1,page-id-2
NOTION1_DATABASE_IDS=database-id-1
NOTION1_SCHEDULES=3600
```

### IMAP Connector

The IMAP connector ingests emails from any IMAP server over implicit TLS or STARTTLS (Gmail, Outlook,
Exchange, self-hosted, etc.). Each email becomes a document with subject as title, parsed body as
content, and sender/recipient metadata (including Cc/Bcc). Mailboxes are auto-discovered when not
specified.

Server certificates are always verified (hostname + trust chain) — self-signed certificates will be
rejected unless the server's CA is trusted by the environment running the connector.

```yaml
# config.yaml

sources:
  - type: "imap"
    name: "imap1"
    config:
      host: "${IMAP1_HOST}"
      port: 993                     # optional, default 993 (IMAPS), or 143 when use_starttls is set
      username: "${IMAP1_USERNAME}"
      password: "${IMAP1_PASSWORD}" # app-specific password for Gmail
      mailboxes: "${IMAP1_MAILBOXES}" # optional, comma-separated; remove this line (not just the env var) to ingest all mailboxes
      since: "2024-01-01"            # optional, only ingest messages on or after this date (YYYY-MM-DD)
      use_starttls: false            # optional, default false; connect plaintext then upgrade via STARTTLS instead of implicit TLS
      schedules: "${IMAP1_SCHEDULES}"
```

```dotenv
# .env.rag

IMAP1_HOST=imap.example.com
IMAP1_USERNAME=user@example.com
IMAP1_PASSWORD=your-app-password
IMAP1_MAILBOXES=INBOX,Sent
IMAP1_SCHEDULES=3600
```

### OneDrive Connector

The OneDrive connector ingests files from Microsoft OneDrive for Business (Microsoft 365) using App
authentication (client credentials). Files can be selected by folder ID, folder path, file IDs, or file
paths. Recursive subfolder traversal and MIME type filtering are supported.

> **Note:** Only OneDrive for Business is supported. OneDrive Personal accounts are not supported.

The Azure app registration needs the **application** permission `Files.Read.All` with admin consent
granted. Without it, Graph API calls fail with a 403 error.

```yaml
# config.yaml

sources:
  - type: "onedrive"
    name: "onedrive1"
    config:
      client_id: "${ONEDRIVE1_CLIENT_ID}"
      client_secret: "${ONEDRIVE1_CLIENT_SECRET}"
      tenant_id: "${ONEDRIVE1_TENANT_ID}"
      userprincipalname: "${ONEDRIVE1_USER_PRINCIPAL_NAME}"
      folder_path: "Documents/Reports"  # optional: hardcode directly in config
      folder_id:                        # optional: OneDrive folder ID
      file_ids:                         # optional: comma-separated file IDs
      file_paths:                       # optional: comma-separated file paths
      mime_types:                       # optional: comma-separated MIME types to filter
      recursive: true                   # optional, default true
      max_file_size_mb: 50              # optional, default 50; files larger than this are skipped
      schedules: "${ONEDRIVE1_SCHEDULES}"
```

```dotenv
# .env.rag

ONEDRIVE1_CLIENT_ID=your-azure-app-client-id
ONEDRIVE1_CLIENT_SECRET=your-azure-app-client-secret
ONEDRIVE1_TENANT_ID=your-azure-tenant-id
ONEDRIVE1_USER_PRINCIPAL_NAME=user@your-org.onmicrosoft.com
ONEDRIVE1_SCHEDULES=3600
```

### GitHub Connector

The GitHub connector ingests repository files and optionally issues from a GitHub repository.
Supports PAT and GitHub App authentication, branch or commit targeting, file extension/directory
filters, and issue label filters.

```yaml
# config.yaml

sources:
  - type: "github"
    name: "github1"
    config:
      personal_token: "${GITHUB1_PERSONAL_TOKEN}"
      # GitHub App auth (mutually exclusive with personal_token):
      #github_app_id: "${GITHUB1_APP_ID}"
      #github_app_installation_id: "${GITHUB1_APP_INSTALLATION_ID}"
      #github_app_private_key: "${GITHUB1_APP_PRIVATE_KEY}"
      owner: "${GITHUB1_OWNER}"
      repo: "${GITHUB1_REPO}"
      branch: "main"                    # optional, default "main" (mutually exclusive with commit_sha)
      #commit_sha: ""                   # optional (mutually exclusive with branch)
      include_extensions: "md,py"       # optional, comma-separated (mutually exclusive with exclude_extensions)
      #exclude_extensions: ""           # optional (mutually exclusive with include_extensions)
      #include_directories: ""          # optional, comma-separated (mutually exclusive with exclude_directories)
      #exclude_directories: ""          # optional (mutually exclusive with include_directories)
      include_issues: false             # optional, default false
      #include_issues_labels: ""        # optional, comma-separated (mutually exclusive with exclude_issues_labels)
      #exclude_issues_labels: ""        # optional (mutually exclusive with include_issues_labels)
      concurrent_requests: 5            # optional, default 5
      schedules: "${GITHUB1_SCHEDULES}"
```

```dotenv
# .env.rag

GITHUB1_PERSONAL_TOKEN=your-personal-access-token
# GitHub App auth (alternative to personal token):
#GITHUB1_APP_ID=
#GITHUB1_APP_INSTALLATION_ID=
#GITHUB1_APP_PRIVATE_KEY=
GITHUB1_OWNER=your-org-or-username
GITHUB1_REPO=your-repo-name
GITHUB1_SCHEDULES=3600
```

### GitLab Connector

The GitLab connector ingests repository files and optionally issues from a GitLab project.
Supports GitLab.com and self-hosted instances via a Personal Access Token with `read_api` scope.

```yaml
# config.yaml

sources:
  - type: "gitlab"
    name: "gitlab1"
    config:
      gitlab_url: "${GITLAB1_URL}"          # e.g. https://gitlab.com
      personal_token: "${GITLAB1_TOKEN}"
      project_id: 12345678                  # integer project ID, required
      ref: "main"                           # optional, branch/tag/commit, default "main"
      #path: "docs"                         # optional, limit to sub-directory
      #file_path: "README.md"               # optional, single file only
      recursive: true                       # optional, default true
      files_iterator: true                  # optional, use iterator pagination to fetch all files (default true); set to false to limit to 20 files (GitLab API default page size)
      include_issues: false                 # optional, default false
      #issues_state: "opened"              # optional: opened/closed/all, default "opened"
      #issues_labels: "bug,docs"           # optional, comma-separated
      #issues_assignee: "username"         # optional
      #issues_author: "username"           # optional
      #issues_milestone: "v1.0"            # optional
      #issues_search: "keyword"            # optional
      #issues_get_all: true                # optional, fetch all pages, default true; set to false to limit to 20 issues (GitLab API default page size)
      #issues_scope: "created_by_me"       # optional: created_by_me/assigned_to_me/all
      #issues_type: "issue"                # optional: issue/incident/test_case/task
      #issues_confidential: false          # optional
      #issues_non_archived: true           # optional
      #issues_iids: [1, 2, 3]              # optional, filter by specific issue IDs
      #issues_created_after: "2024-01-01T00:00:00Z"   # optional, ISO-8601
      #issues_created_before: "2024-12-31T23:59:59Z"  # optional, ISO-8601
      #issues_updated_after: "2024-01-01T00:00:00Z"   # optional, ISO-8601
      #issues_updated_before: "2024-12-31T23:59:59Z"  # optional, ISO-8601
      schedules: "${GITLAB1_SCHEDULES}"

  # With issue ingestion and filters:
  #- type: "gitlab"
  #  name: "gitlab2"
  #  config:
  #    gitlab_url: "${GITLAB2_URL}"
  #    personal_token: "${GITLAB2_TOKEN}"
  #    project_id: 87654321
  #    include_issues: true
  #    issues_state: "opened"            # opened/closed/all, default "opened"
  #    issues_labels: "bug,feature"      # optional, comma-separated
  #    issues_assignee: "username"       # optional
  #    issues_author: "username"         # optional
  #    issues_milestone: "v2.0"          # optional
  #    issues_search: "keyword"          # optional
  #    issues_get_all: true              # optional, fetch all pages, default true; set to false to limit to 20 issues (GitLab API default page size)
  #    issues_scope: "created_by_me"     # optional: created_by_me/assigned_to_me/all
  #    issues_type: "issue"              # optional: issue/incident/test_case/task
  #    issues_confidential: false        # optional
  #    issues_non_archived: true         # optional
  #    issues_iids: [1, 2, 3]            # optional, filter by specific issue IIDs; a YAML list or a comma-separated string ("1,2,3") both work
  #    issues_created_after: "2024-01-01T00:00:00Z"   # optional, ISO-8601
  #    issues_created_before: "2024-12-31T23:59:59Z"  # optional, ISO-8601
  #    issues_updated_after: "2024-01-01T00:00:00Z"   # optional, ISO-8601
  #    issues_updated_before: "2024-12-31T23:59:59Z"  # optional, ISO-8601
  #    schedules: "${GITLAB2_SCHEDULES}"
```

```dotenv
# .env.rag

GITLAB1_URL=https://gitlab.com
GITLAB1_TOKEN=glpat-xxxxxxxxxxxxxxxxxxxx
GITLAB1_SCHEDULES=3600
```

### Dropbox Connector

The Dropbox connector ingests files from Dropbox using the official Dropbox Python SDK.
Supports ingesting from specific paths or the entire account root, with optional extension and directory name filters.
Requires a [Dropbox access token](https://www.dropbox.com/developers/apps) with `files.content.read` and `files.metadata.read` scopes.

```yaml
# config.yaml

sources:
  - type: "dropbox"
    name: "dropbox1"
    config:
      access_token: "${DROPBOX1_ACCESS_TOKEN}"
      # Paths to ingest (optional). If omitted, ingests everything from root recursively.
      paths:
        - "/Documents/Engineering"
        - "/Shared/Wiki"
      # Extension filters (mutually exclusive, optional):
      #include_extensions: "md,docx,pdf"   # only these extensions
      #exclude_extensions: "png,jpg,gif"   # all except these
      # Directory name filters (mutually exclusive, optional):
      #include_directories: "source,docs"  # only these folder names
      #exclude_directories: "archive,tmp"  # all except these folder names
      schedules: "${DROPBOX1_SCHEDULES}"
```

```dotenv
# .env.rag

DROPBOX1_ACCESS_TOKEN=sl.xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
DROPBOX1_SCHEDULES=3600
```

### Confluence Connector

The Confluence connector ingests pages from Atlassian Confluence Cloud or Server/Data Center.
It supports 5 discovery modes and 5 authentication strategies.

**Discovery modes** (exactly one required):

| Mode | Config key | Description |
|------|-----------|-------------|
| Space | `space_key` | All pages in a space |
| Page IDs | `page_ids` | Comma-separated list of page IDs |
| Label | `page_label` | All pages with a given label |
| CQL | `cql` | Arbitrary CQL query |
| Folder | `folder_id` | All pages inside a folder |

**Auth strategies** (mutually exclusive):

| Strategy | Keys | Use case |
|----------|------|----------|
| Cloud basic | `username` + `api_token` | Confluence Cloud (recommended) |
| Server basic | `username` + `password` | Confluence Server / Data Center |
| Bearer token | `api_token` only | Server/DC PAT — requires `cloud: false` |
| OAuth2 | `oauth2`: `{client_id: "...", token: {access_token: "...", token_type: "..."}}` | Atlassian OAuth 2.0 |
| Cookies | `cookies`: browser session cookies dict (e.g. from `atlassian.utils.parse_cookie_file()`) | Session-based auth |

```yaml
# config.yaml

sources:
  - type: "confluence"
    name: "confluence1"
    config:
      base_url: "${CONFLUENCE1_BASE_URL}"
      username: "${CONFLUENCE1_USERNAME}"
      api_token: "${CONFLUENCE1_API_TOKEN}"
      space_key: "${CONFLUENCE1_SPACE_KEY}"
      page_status: "current"        # optional: filter by status
      max_pages: 50
      schedules: "${CONFLUENCE1_SCHEDULES}"
```

```dotenv
# .env.rag

CONFLUENCE1_BASE_URL=https://yoursite.atlassian.net/wiki
CONFLUENCE1_USERNAME=you@example.com
CONFLUENCE1_API_TOKEN=your-api-token
#CONFLUENCE1_PASSWORD=your-password  # mutually exclusive with API_TOKEN
CONFLUENCE1_SPACE_KEY=ENG
CONFLUENCE1_PAGE_IDS=123456,789012
CONFLUENCE1_PAGE_LABEL=meeting-notes
CONFLUENCE1_CQL=space = 'ENG' AND type = page
CONFLUENCE1_FOLDER_ID=12345
CONFLUENCE1_SCHEDULES=3600
```

### SharePoint Connector

The SharePoint connector ingests files from SharePoint document libraries or site pages.
Authentication is via Microsoft Entra ID (client credentials / app registration).

Supports two modes:
- **File mode** (`sharepoint_type: file`, default): load files from a drive/folder
- **Page mode** (`sharepoint_type: page`): load SharePoint site pages

Set `transcribe_videos: true` to transcribe video files in file mode and the SharePoint-hosted videos on a page in page
mode. The transcript of a page video is added after the page text. Videos larger than `max_video_mb` are skipped.
Transcription runs on the CPU, so it is slow for long videos. Set `video_asr_model` (default `WHISPER_TINY`) to use a
different Docling Whisper model. Turning `transcribe_videos` on or off ingests every page again on the next run.

```yaml
# config.yaml

sources:
  # Loading files from a SharePoint drive
  - type: "sharepoint"
    name: "sharepoint1"
    config:
      client_id: "${SHAREPOINT1_CLIENT_ID}"
      client_secret: "${SHAREPOINT1_CLIENT_SECRET}"
      tenant_id: "${SHAREPOINT1_TENANT_ID}"
      # sharepoint_site_id can be provided instead of sharepoint_site_name
      sharepoint_site_name: "MySite"
      # sharepoint_host_name and sharepoint_relative_url are passed through to
      # the reader but do NOT replace sharepoint_site_name / sharepoint_site_id
      # for site lookup. At least one of site_name or site_id is required.
      # sharepoint_host_name: "contoso.sharepoint.com"
      # sharepoint_relative_url: "sites/YourSiteName"
      # sharepoint_folder_id can be provided instead of sharepoint_folder_path
      sharepoint_folder_path: "Documents/Reports"
      sharepoint_type: "file"                   # "file" (default) or "page"
      recursive: true
      #transcribe_videos: false                 # optional, default false, transcribe videos (.mp4, .avi, .mov, .mkv, .webm)
      #max_video_mb: 500                        # optional, default 500, largest video in MiB
      schedules: "${SHAREPOINT1_SCHEDULES}"

  # Loading SharePoint site pages
  - type: "sharepoint"
    name: "sharepoint2"
    config:
      client_id: "${SHAREPOINT2_CLIENT_ID}"
      client_secret: "${SHAREPOINT2_CLIENT_SECRET}"
      tenant_id: "${SHAREPOINT2_TENANT_ID}"
      sharepoint_site_name: "TeamSite"
      sharepoint_type: "page"
      schedules: "${SHAREPOINT2_SCHEDULES}"
```

```dotenv
# .env.rag

SHAREPOINT1_CLIENT_ID=your-azure-app-client-id
SHAREPOINT1_CLIENT_SECRET=your-azure-app-client-secret
SHAREPOINT1_TENANT_ID=your-azure-tenant-id
SHAREPOINT1_SCHEDULES=3600

# sharepoint2 (site pages example above) uses its own set of variables:
SHAREPOINT2_CLIENT_ID=your-azure-app-client-id
SHAREPOINT2_CLIENT_SECRET=your-azure-app-client-secret
SHAREPOINT2_TENANT_ID=your-azure-tenant-id
SHAREPOINT2_SCHEDULES=3600
```

### BookStack Connector

The BookStack connector ingests shelves, books, chapters, and pages from a BookStack instance via the REST API.

```yaml
# config.yaml

sources:
  - type: "bookstack"
    name: "bookstack1"
    config:
      base_url: "${BOOKSTACK1_BASE_URL}"
      token_id: "${BOOKSTACK1_TOKEN_ID}"
      token_secret: "${BOOKSTACK1_TOKEN_SECRET}"
      item_types:              # optional, default: pages
        - "shelves"
        - "books"
        - "chapters"
        - "pages"
      schedules: "${BOOKSTACK1_SCHEDULES}"
```

```dotenv
# .env.rag

BOOKSTACK1_BASE_URL=https://wiki.example.com
BOOKSTACK1_TOKEN_ID=your-token-id
BOOKSTACK1_TOKEN_SECRET=your-token-secret
BOOKSTACK1_SCHEDULES=3600
```

### Outlook Connector

The Outlook connector ingests emails from a Microsoft 365 mailbox via the Microsoft Graph API.
Authenticates directly against Microsoft Entra ID using the OAuth2 client credentials flow
(app-only, non-interactive) and fetches messages via Graph.

> **Note:** Client credentials authentication (app-only flow) is only supported for
> **Microsoft 365 / Entra ID work or school accounts**. Personal Microsoft accounts are not supported.
> Requires an Azure app registration that can read the target mailbox.
>
> **Warning:** The Entra ID `Mail.Read` **application** permission (with admin consent) is
> unscoped and grants access to **every mailbox in the tenant** — `user_email` only selects
> which mailbox this connector queries, it does not restrict what the app registration can reach.
> To limit access, assign the **Application Mail.Read** role with a management scope using
> [RBAC for Applications in Exchange Online](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac)
> (the successor to the older Application Access Policy mechanism), then **remove the unscoped
> `Mail.Read` grant from Entra ID**. The two grants combine as a union, so if the Entra ID grant
> stays, the scope has no effect.

```yaml
# config.yaml

sources:
  - type: "outlook"
    name: "outlook1"
    config:
      client_id: "${OUTLOOK1_CLIENT_ID}"
      client_secret: "${OUTLOOK1_CLIENT_SECRET}"
      tenant_id: "${OUTLOOK1_TENANT_ID}"
      user_email: "${OUTLOOK1_USER_EMAIL}"
      folder: "Inbox"           # optional, default Inbox; custom display names are resolved automatically
      num_mails: 100            # optional, default 10
      html_to_text: true        # optional, default true; set to false to keep raw HTML email bodies
      schedules: "${OUTLOOK1_SCHEDULES}"
```

```dotenv
# .env.rag

OUTLOOK1_CLIENT_ID=your-azure-app-client-id
OUTLOOK1_CLIENT_SECRET=your-azure-app-client-secret
OUTLOOK1_TENANT_ID=your-azure-tenant-id
OUTLOOK1_USER_EMAIL=user@company.onmicrosoft.com
OUTLOOK1_SCHEDULES=3600
```

### Trello Connector

The Trello connector ingests cards from Trello boards using the `py-trello` Python wrapper.
Supports ingesting from specific boards or all accessible boards, with optional comment ingestion.
Requires a [Trello API key and token](https://trello.com/apps/admin) with `read` scope.

```yaml
# config.yaml

sources:
  - type: "trello"
    name: "trello1"
    config:
      api_key: "${TRELLO1_API_KEY}"
      api_token: "${TRELLO1_API_TOKEN}"
      #board_ids: "${TRELLO1_BOARD_IDS}"  # optional, comma-separated; omit to ingest all boards
      load_comments: false                # optional, default false
      max_comments: 10                    # optional, default 10
      schedules: "${TRELLO1_SCHEDULES}"
```

```dotenv
# .env.rag

TRELLO1_API_KEY=your-trello-api-key
TRELLO1_API_TOKEN=your-trello-api-token
TRELLO1_BOARD_IDS=boardid1,boardid2
TRELLO1_SCHEDULES=3600
```

### GitBook Connector

The GitBook connector ingests pages from GitBook spaces via the GitBook REST API.
If `space_ids` is omitted, all spaces accessible to the token are ingested automatically.

```yaml
# config.yaml

sources:
  - type: "gitbook"
    name: "gitbook1"
    config:
      api_token: "${GITBOOK1_API_TOKEN}"
      schedules: "${GITBOOK1_SCHEDULES}"
      #space_ids:                   # optional; if omitted, all accessible spaces are ingested
      #  - "space_abc123"
```

```dotenv
# .env.rag

GITBOOK1_API_TOKEN=your-gitbook-api-token
GITBOOK1_SCHEDULES=3600
```

### Database Connector

The Database connector ingests rows from MySQL or PostgreSQL databases by executing a pre-configured SQL
SELECT query. Each row becomes a document in the vector store.

**Required columns** — the query must return these four columns:

| Column | Description |
|---|---|
| `id` | Unique row identifier (used as document ID) |
| `title` | Human-readable name of the item |
| `updated_at` | Last modification timestamp (ISO-8601 string or datetime) |
| `content` | Main text body to embed |

Additional columns can be stored in document metadata via `metadata_columns`.

```yaml
# config.yaml

sources:
  - type: "database"
    name: "postgres1"
    config:
      type: "postgres"                              # "postgres" or "mysql"
      connection_string: "${DB_POSTGRES1_CONNECTION_STRING}"
      query: "SELECT id, title, updated_at, content, author, year FROM books LIMIT 100"
      metadata_columns: "author,year"               # optional: extra columns in metadata
      schedules: "${DB_POSTGRES1_SCHEDULES}"

  - type: "database"
    name: "mysql1"
    config:
      type: "mysql"
      connection_string: "${DB_MYSQL1_CONNECTION_STRING}"
      query: "SELECT id, title, updated_at, content FROM articles"
      schedules: "${DB_MYSQL1_SCHEDULES}"
```

```dotenv
# .env.rag

# PostgreSQL
DB_POSTGRES1_CONNECTION_STRING=postgresql+psycopg2://user:pass@db-host/mydb
DB_POSTGRES1_SCHEDULES=3600

# MySQL
DB_MYSQL1_CONNECTION_STRING=mysql+pymysql://user:pass@db-host/mydb
DB_MYSQL1_SCHEDULES=3600
```

### Fireflies Connector

The Fireflies connector ingests meeting transcripts from [Fireflies.ai](https://fireflies.ai) via its
GraphQL API. Document content is composed from the transcript summary (overview, outline/sentences, notes).
Metadata collected per transcript includes: title, host_email, organizer_email, participants, date,
transcript_url, duration, meeting_link, speakers, keywords, gist, action_items.

```yaml
# config.yaml

sources:
  - type: "fireflies"
    name: "fireflies1"
    config:
      api_key: "${FIREFLIES_API_KEY}"
      schedules: "${FIREFLIES_SCHEDULES}"
      filter_keyword: ""            # optional, filter by title keyword
      filter_fromDate: ""           # optional, ISO 8601 e.g. 2024-01-01T00:00:00.000Z
      filter_toDate: ""             # optional, ISO 8601
      filter_hostEmail: ""          # optional, filter by host email
      filter_organizers: ""         # optional, filter by organizer email(s), comma-separated
      filter_channel_id: ""         # optional, filter by channel ID
      max_items: 100                # optional, default 100
```

```dotenv
# .env.rag

FIREFLIES_API_KEY=your-fireflies-api-key
FIREFLIES_SCHEDULES=3600
```

### Wiki.js Connector

The Wiki.js connector ingests pages from a [Wiki.js](https://js.wiki) v2 instance via the GraphQL API.
The `markdown`, `html` and `asciidoc` content types are handled; HTML and the rendered HTML of asciidoc pages
are automatically converted to Markdown. Metadata collected per page includes: page_id, path, locale, title,
url, created_at, updated_at, tags, is_published.

> **Only Wiki.js v2 is supported.** Wiki.js v3 replaces the GraphQL API with a REST API, so this connector
> does not work with v3.

The API token requires three permission scopes:

- `read:pages` — required for page discovery and metadata
- `manage:pages` (or `delete:pages`) — required by the Wiki.js `pages.single` call, see [requarks/wiki#8065](https://github.com/requarks/wiki/discussions/8065)
- `read:source` — required for page content

The group of the API key also needs a page rule that grants `read:pages` and `manage:pages` (or `delete:pages`) on the pages to ingest. To ingest all pages, use the match type **Path Starts With** with an empty path. Without a matching rule, Wiki.js lists no pages or rejects every page fetch.

```yaml
# config.yaml

sources:
  - type: "wikijs"
    name: "wikijs1"
    config:
      base_url: "${WIKIJS1_BASE_URL}"
      api_token: "${WIKIJS1_API_TOKEN}"   # needs read:pages, read:source and manage:pages (or delete:pages) scopes
      schedules: "${WIKIJS1_SCHEDULES}"
      #paths:                             # optional; ingest only pages under these path prefixes
      #  - "/engineering"
      #  - "/product"
      #tags: "public"                     # optional; server-side tag filter (comma-separated)
      #locale: "en"                       # optional; server-side locale filter
      #include_unpublished: false         # optional, default false
```

```dotenv
# .env.rag

WIKIJS1_BASE_URL=https://wiki.example.com
WIKIJS1_API_TOKEN=your-api-token
WIKIJS1_SCHEDULES=3600
```

### Bitbucket Connector

The Bitbucket connector ingests files, and optionally pull requests, from Bitbucket Cloud repositories via the Bitbucket REST API v2.0. Supports workspace/repository scoping, branch selection, recursive file walking, and include/exclude filtering on file extensions and directories.

Authenticates with a Bitbucket [API token](https://support.atlassian.com/bitbucket-cloud/docs/api-tokens/) (not an app password) — create one scoped to `read:repository:bitbucket`, and also `read:pullrequest:bitbucket` when you turn on pull request ingestion. Basic auth on the REST API uses your Atlassian account **email** as `username` together with the API token; a Bitbucket profile username returns 401.

> **Note:** `include_extensions` and `exclude_extensions` are mutually exclusive. `include_directories` and `exclude_directories` are mutually exclusive.

**Pull requests.** Set `include_pull_requests: true` to ingest one item per pull request: title, state, author, reviewers, branches, dates, decline reason and description. `pull_request_states` selects the states (`open`, `merged`, `declined`, `superseded`; default `open,merged,declined`). Set `include_pull_request_comments: true` (requires `include_pull_requests`) to add the comments of each pull request, the 50 newest per pull request. This costs one extra request per changed pull request that has comments; Bitbucket Cloud limits repository endpoints to about 1,000 requests per hour. The file filters apply to files only, not to pull requests. Adding or deleting a comment is detected, but editing the text of an existing comment is not, until the pull request changes for another reason. Comments older than the 50 newest are left out and a warning is logged.

> **Issues are not supported.** Atlassian removed the native Bitbucket Cloud issue tracker and its API endpoints on 20 August 2026 ([CHANGE-3071](https://developer.atlassian.com/cloud/bitbucket/changelog#CHANGE-3071)).

```yaml
# config.yaml

sources:
  - type: "bitbucket"
    name: "bitbucket1"
    config:
      username: "${BITBUCKET1_USERNAME}"    # Atlassian account email
      api_token: "${BITBUCKET1_API_TOKEN}"
      workspace: "${BITBUCKET1_WORKSPACE}"
      repo: "${BITBUCKET1_REPO}"
      #branch: "${BITBUCKET1_BRANCH}"       # optional; leave commented to use the repo's default branch (resolved via API)
      include_extensions: "md,txt"          # optional (mutually exclusive with exclude_extensions)
      include_directories: "docs"           # optional (mutually exclusive with exclude_directories)
      #include_pull_requests: true          # optional, default false (token scope read:pullrequest:bitbucket)
      #pull_request_states: "open,merged,declined"  # optional: open, merged, declined, superseded
      #include_pull_request_comments: true  # optional, default false; requires include_pull_requests
      schedules: "${BITBUCKET1_SCHEDULES}"
```

```dotenv
# .env.rag

BITBUCKET1_USERNAME=your-atlassian-account@example.com
BITBUCKET1_API_TOKEN=your-api-token
BITBUCKET1_WORKSPACE=your-workspace-slug
BITBUCKET1_REPO=your-repo-slug
#BITBUCKET1_BRANCH=main  # optional
BITBUCKET1_SCHEDULES=3600
```

## Single Sign-On (SSO)

mAItion inherits full SSO support from OpenWebUI. SSO is disabled by default and configured
entirely via environment variables in `.env` (copied from `.env.openwebui.example`).

### Google OAuth2 example

1. Create OAuth2 credentials in [Google Cloud Console](https://console.cloud.google.com/apis/credentials).
   Set the authorized redirect URI to `http(s)://your-domain/oauth/google/callback`.
2. Add to `.env`:

```dotenv
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-client-secret
ENABLE_OAUTH_SIGNUP=True
```

3. Restart the OpenWebUI service: `docker compose up -d openwebui`
4. Visit http://localhost:3000 — a **Continue with Google** button will appear on the login page.

For all supported providers (Microsoft/Azure AD, GitHub, generic OIDC, trusted header SSO),
full configuration reference, and common gotchas, see the
[mAItion SSO docs](https://docs.maition.com/configuration/sso) and the
[OpenWebUI SSO troubleshooting guide](https://docs.openwebui.com/troubleshooting/sso/).

## Embeddings and Inference

### Embeddings support

Both local and remote OpenAI-compatible models are supported for embeddings:

* `Local` (running arbitrary embedding models from HuggingFace)
* `OpenRouter`
* `OpenAI` or `OpenAI`-compatible

### Inference support

Both local and remote OpenAI-compatible models are supported for inference:

* `OpenRouter`
* `OpenAI` or `OpenAI`-compatible

### Embeddings-only HuggingFace local model

You can configure the service to use **local embeddings** only, in this mode
you can use any embedding model supported by HuggingFace. Inference is disabled in
this mode, so you won't be able to use the **rephrase** endpoint.

```yaml
# config.yaml

embedding:
  provider: local
  # you can use any embedding model supported by HuggingFace
  model_config: sentence-transformers/all-MiniLM-L6-v2
  embedding_dim: 384

inference:
  provider: None
  model_config: None
```

### Embeddings-only OpenRouter/OpenAI model

You can configure the service to use **remote embeddings**, in this mode
you can use any embedding model supported by OpenRouter/OpenAI. Inference is disabled in
this mode, so you won't be able to use the **rephrase** endpoint.

```yaml
# config.yaml

embedding:
  provider: openrouter
  model_config: text-embedding-3-small
  embedding_dim: 1536

inference:
  provider: None
  model_config: None
```

You must set `OPENROUTER_API_KEY` and `OPENROUTER_API_BASE` in the `.env.rag` file.

### Embeddings and inference OpenRouter/OpenAI model

You can configure the service to use **remote embeddings** and **remote inference**, in this mode
you can use any embedding and inference models supported by OpenRouter/OpenAI.

```yaml
# config.yaml

embedding:
  provider: openrouter
  model_config: text-embedding-3-small
  embedding_dim: 1536

inference:
  provider: openrouter
  model_config: gpt-4o
```

You must set `OPENROUTER_API_KEY` and `OPENROUTER_API_BASE` in the `.env.rag` file.

## Reference of the `config.yaml`

The `config.yaml` file contains the main configuration of the service.

> Environment variables (`${...}`) in the config file are evaluated at runtime.

```yaml
sources: # holds the list of sources to ingest from (Connectors)

  - type: # type of the connector (s3, mediawiki, serpapi, database)
    name: # arbitrary name for the connector, will be stored in metadata
    enabled: true # optional, set to false to skip this source entirely (default: true)
    config:
      # connector specific configuration
      schedules: "${S3_ACCOUNT1_SCHEDULES}"

# configures models and dimensions for embeddings
embedding:
  provider: openrouter # `openrouter`/`openai` or `local` for local HuggingFace embeddings
  model_config: text-embedding-3-small # model to use
  embedding_dim: 1536 # dimensions (check with the model docs)

# configures the LLM provider and model
inference:
  provider: openrouter # `openrouter`/`openai`
  model_config: gpt-4o # model to use

# vector store configuration
vector_store:
  table_name: embeddings
  hybrid_search: true # whether to use hybrid search or not
  chunk_size: 512 # chunk size for vector indexing
  chunk_overlap: 50 # overlap between chunks
  # hnsw indexes settings
  hnsw:
    hnsw_m: 16 # number of neighbors
    hnsw_ef_construction: 64 # ef construction parameter for HNSW
    hnsw_ef_search: 40 # ef search parameter for HNSW
    hnsw_dist_method: vector_cosine_ops # distance metric for HNSW
```

## Tech Stack

* [Rag-Of-All-Trades](https://github.com/wikiteq/rag-of-all-trades) v0.1 as a RAG backend
* [OpenWebUI](https://github.com/open-webui/open-webui) v0.6.5 as a front-end

## Troubleshooting

### OpenWebUI does not start

The `openwebui` service depends on the `api` service healthiness and will remain pending until the API service
is online. Check the `api` container for any errors, review the `config.yaml` and `.env.rag` for typos.

### HuggingFace connection timeout

```
requests.exceptions.ReadTimeout: (ReadTimeoutError("HTTPSConnectionPool(host='huggingface.co', port=443): Read timed out. (read timeout=10)"), '(Request ID: da122313-e11f-4d54-b4f3-187abfea0ca3)')
```

OpenWebUI downloads some HuggingFace models during first boot. Sometimes HuggingFace endpoints may timeout.
In this scenario just run `docker compose down -v` to wipe the stack and start over with `docker compose up -d`

## Star History

<a href="https://www.star-history.com/?repos=WikiTeq%2FmAItion&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=WikiTeq/mAItion&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=WikiTeq/mAItion&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=WikiTeq/mAItion&type=date&legend=top-left" />
 </picture>
</a>
