[English](README.md) | [简体中文](docs/README-zh.md) | [繁體中文](docs/README-zh-Hant.md) | [Русский](docs/README-ru.md)

# EmbedCrate

**Open-source, self-hosted text embeddings and reranking API.**

[![Build Status](https://github.com/hwdsl2/embedcrate/actions/workflows/main.yml/badge.svg)](https://github.com/hwdsl2/embedcrate/actions/workflows/main.yml) &nbsp;[![Docker Pulls](https://raw.githubusercontent.com/hwdsl2/badges/main/img/docker-pulls-embeddings-server.svg)](https://hub.docker.com/r/hwdsl2/embeddings-server) &nbsp;[![License: MIT](docs/images/license.svg)](https://opensource.org/licenses/MIT)

Run text embeddings and reranking on your own server with EmbedCrate. Powered by [Hugging Face Text Embeddings Inference (TEI)](https://github.com/huggingface/text-embeddings-inference), it provides an OpenAI-compatible `/v1/embeddings` API and an optional `/rerank` endpoint, with configurable models and persistent caching.

> Previously known as `docker-embeddings`, maintained by [hwdsl2](https://github.com/hwdsl2). The Docker image name remains `hwdsl2/embeddings-server`.

**Features:**

- **OpenAI-compatible API:** `POST /v1/embeddings` for embedding requests from compatible OpenAI SDKs and apps.
- **Private, local processing:** text data stays on your server and is not sent to third parties.
- **Reranking:** use `POST /rerank` with a cross-encoder model to re-score retrieved documents for higher retrieval accuracy.
- **Embedding models:** choose from `BAAI/bge-small-en-v1.5`, `BAAI/bge-m3`, `nomic-embed-text-v1.5`, and more.
- **High-performance backend:** powered by [Hugging Face TEI](https://github.com/huggingface/text-embeddings-inference), a high-performance embeddings server written in Rust.
- **Offline operation:** run without internet access using pre-cached models (`EMBED_LOCAL_ONLY`).
- **Automated builds:** images are automatically built and published through [GitHub Actions](https://github.com/hwdsl2/embedcrate/actions).

Also available as part of the [Self-Hosted AI Stack](https://github.com/hwdsl2/self-hosted-ai-stack), which deploys a complete self-hosted AI stack with a single command.

> 📘 **The Self-Hosted AI Builder’s Guide** shows how to configure this service and connect it to other self-hosted AI tools. **Ebook now $0.99** on [Kindle](https://books2read.com/aiguide?store=amazon) and [Google Play](https://books2read.com/aiguide?store=google) · [Paperback](https://books2read.com/aiguide?store=amazon-paperback&format=PAPERBACK)

## Quick start

Use this command to set up a text embeddings server:

```bash
docker run \
    --name embeddings \
    --restart=always \
    -v embeddings-data:/var/lib/embeddings \
    -p 8000:8000 \
    -d hwdsl2/embeddings-server
```

> [!NOTE]
> For internet-facing deployments, use a [reverse proxy](#using-a-reverse-proxy) to add HTTPS. Also replace `-p 8000:8000` with `-p 127.0.0.1:8000:8000` in the `docker run` command above, to prevent direct access to the unencrypted port.

The default model `BAAI/bge-small-en-v1.5` (~130 MB) is downloaded and cached on first start. Check the logs to confirm the server is ready:

```bash
docker logs embeddings
```

Once you see "Text embeddings server is ready", generate your first embeddings:

Fresh persistent installations require an API key. Retrieve it for the following examples:

```bash
embed_api_key="$(docker exec embeddings embed_manage --getkey)"
```

```bash
curl http://your_server_ip:8000/v1/embeddings \
    -H "Authorization: Bearer $embed_api_key" \
    -H "Content-Type: application/json" \
    -d '{"input": "The quick brown fox", "model": "text-embedding-ada-002"}'
```

**Response:**
```json
{"object":"list","data":[{"object":"embedding","embedding":[0.032,...,-0.017],"index":0}],"model":"BAAI/bge-small-en-v1.5","usage":{"prompt_tokens":5,"total_tokens":5}}
```

## Community

- 📬 [Get project updates and free deployment guides](https://selfhostedstack.beehiiv.com/subscribe?utm_campaign=ai) (1–2 emails/month)
- 💬 Join the [r/selfhostedstack](https://www.reddit.com/r/selfhostedstack/) community for discussions and showcases
- ⭐ Star the repository if you find it useful — it helps others discover it

<details>
<summary>Self-hosted VPN & networking projects</summary>

- [Setup IPsec VPN](https://github.com/hwdsl2/setup-ipsec-vpn)
- [IPsec VPN on Docker](https://github.com/hwdsl2/docker-ipsec-vpn-server)
- [WireGuard](https://github.com/hwdsl2/docker-wireguard)
- [OpenVPN](https://github.com/hwdsl2/docker-openvpn)
- [Headscale](https://github.com/hwdsl2/docker-headscale)

</details>

## Requirements

- A Linux server (local or cloud) with Docker installed
- Supported architectures: `amd64` (x86_64), `arm64` (aarch64, e.g. AWS Graviton, Apple Silicon VMs)
- Minimum RAM: ~250 MB free for the default `BAAI/bge-small-en-v1.5` model (see [model table](#switching-the-model))
- Internet access for the initial model download (the model is cached locally afterwards). Not required if using `EMBED_LOCAL_ONLY=true` with pre-cached models.

For internet-facing deployments, see [Using a reverse proxy](#using-a-reverse-proxy) to add HTTPS.

## Download

Get the trusted build from the [Docker Hub registry](https://hub.docker.com/r/hwdsl2/embeddings-server/):

```bash
docker pull hwdsl2/embeddings-server
```

Alternatively, you may download from [Quay.io](https://quay.io/repository/hwdsl2/embeddings-server):

```bash
docker pull quay.io/hwdsl2/embeddings-server
docker image tag quay.io/hwdsl2/embeddings-server hwdsl2/embeddings-server
```

Supported platforms: `linux/amd64`, `linux/arm64`.

## Environment variables

All variables are optional. Fresh installs with a mounted `/var/lib/embeddings` volume auto-generate a Bearer token. Existing installs without a key remain open for backward compatibility.

This Docker image uses the following variables, that can be declared in an `env` file (see [example](embed.env.example)):

| Variable | Description | Default |
|---|---|---|
| `EMBED_MODEL` | HuggingFace model ID to use for embeddings. See [model table](#switching-the-model) for options. | `BAAI/bge-small-en-v1.5` |
| `EMBED_PORT` | HTTP port for the API (1–65535). | `8000` |
| `EMBED_API_KEY` | Optional Bearer token. Fresh persistent installs auto-generate one. If set, all API requests must include `Authorization: Bearer <key>`. Set explicitly empty to disable authentication. | Auto-generated for fresh persistent installs |
| `EMBED_HF_TOKEN` | HuggingFace Hub token for accessing private or gated models. Not required for public models. | *(not set)* |
| `EMBED_LOCAL_ONLY` | When set to any non-empty value (e.g. `true`), disables all HuggingFace model downloads. For offline or air-gapped deployments with pre-cached models. | *(not set)* |
| `EMBED_ENABLED` | Set to `false` to disable the embeddings process (for rerank-only mode). | `true` |
| `RERANK_ENABLED` | Set to `true` to enable the reranking server (cross-encoder model on a separate port). | *(not set)* |
| `RERANK_MODEL` | HuggingFace cross-encoder model ID for reranking. See [reranker models](#reranking). | `BAAI/bge-reranker-v2-m3` |
| `RERANK_PORT` | HTTP port for the reranker API. Defaults to `8000` if embeddings is disabled. | `8001` |
| `RERANK_API_KEY` | Optional Bearer token for the reranker. Falls back to `EMBED_API_KEY` if unset. Set explicitly empty to disable reranker authentication. | *(falls back to `EMBED_API_KEY`)* |
| `EMBED_DISABLE_USAGE_COUNTS` | Set to `1` to disable anonymous aggregate usage counts. | *(not set)* |

**Note:** In your `env` file, you may enclose values in single quotes, e.g. `VAR='value'`. Do not add spaces around `=`. If you change `EMBED_PORT`, update the `-p` flag in the `docker run` command accordingly.

Example using an `env` file:

```bash
cp embed.env.example embed.env
# Edit embed.env with your settings, then:
docker run \
    --name embeddings \
    --restart=always \
    -v embeddings-data:/var/lib/embeddings \
    -v ./embed.env:/embed.env:ro \
    -p 8000:8000 \
    -d hwdsl2/embeddings-server
```

The env file is bind-mounted into the container, so changes are picked up on every restart without recreating the container.

<details>
<summary>Alternatively, pass it with <code>--env-file</code></summary>

```bash
docker run \
    --name embeddings \
    --restart=always \
    -v embeddings-data:/var/lib/embeddings \
    -p 8000:8000 \
    --env-file=embed.env \
    -d hwdsl2/embeddings-server
```

</details>

## Secret files

`EMBED_API_KEY_FILE`, `RERANK_API_KEY_FILE` and `EMBED_HF_TOKEN_FILE` optionally load the embeddings key, reranker key and Hugging Face token from mounted files. Existing configuration works as before when file inputs are unset.

Use a compatible image and a readable, nonempty file. Leave each matching direct variable unset, including empty assignments in container settings or the mounted env file. See the [Compose example](docs/examples/compose.secrets.yml) and expand the instructions below before changing credential sources.

File-sourced auth keys are not saved in the data volume. Before disabling file mode or downgrading, configure another supported credential source to avoid legacy unauthenticated operation.

<details>
<summary>Setup, rotation and rollback</summary>

**Setup**

The mounted env file keeps its existing precedence. Conflicting sources, an empty file path or an invalid file stop startup before credential/configuration writes.

**Note:** If the matching direct variable is inherited from `-e` or Compose `environment`, remove its assignment and recreate the container. Alternatively, remove any direct assignment from the bind-mounted `embed.env`, add the matching `unset` command (for example, `unset EMBED_API_KEY`) before the `_FILE` assignment, and restart once the updated file is visible. This command works in the shell-sourced bind-mounted file; Docker `--env-file` and Compose `env_file` do not execute shell commands. The workaround leaves the old credential in the container configuration until recreation.

Use a readable, nonempty regular file (a symlink to one is accepted). Paths may contain spaces. Only terminal LF/CRLF sequences are removed; embedded line breaks, lone CR, NUL and other controls are rejected. Bearer tokens may contain ASCII letters, digits and `-._~+/`, with optional trailing `=` padding. External permissions and ownership are unchanged.

Choose a compatible published image, or optionally build a local CPU image from this checkout. For a local build, merge the existing configuration with the [Compose override](docs/examples/compose.secrets.yml):

```bash
docker build -t embedcrate:secret-files-candidate .
SECRET_FILE_IMAGE=embedcrate:secret-files-candidate SECRET_FILE_PATH=/absolute/path/to/api-key \
  docker compose -f docker-compose.yml -f docs/examples/compose.secrets.yml config
```

Review the merged configuration before starting only the affected service with the same project, volumes and file arguments. Remove its direct-key assignment first. For ARM64, build with `-f Dockerfile.arm64` and select an ARM64-compatible image. Older published images may ignore these inputs; select an image containing this implementation.

The reranker file counts as an explicit source and prevents fallback to the embeddings key. An unset reranker still inherits the embeddings key; an explicitly empty direct reranker key still disables its auth. `--getkey` reports the embeddings key only, not a separately configured reranker key. The HF-token snapshot also supplies model-download helpers.

**Credential storage**

File-sourced auth keys are not written to persistent `.api_key` files. Existing saved keys remain available when file mode is removed. Management helpers use a private 0700 directory and atomic 0600 startup snapshot under `/run/embeddings-secrets`; `/run` is not necessarily memory-backed. Snapshots are replaced on startup or removed when file mode ends, so source edits/deletion do not change the key reported by `--getkey`. Runtime state is not included in data-volume backups.

File mode requires writable private runtime storage. If you replace `/run` or use a read-only root filesystem, provision the snapshot directory with the service UID and mode 0700.

Upstream processes may still receive the values in environments or arguments; `_FILE` does not provide encryption.

Back up the external secret source separately from container data.

**Rotation and rollback**

Rotation is startup-based. After making new contents visible, restart the affected container and refresh credential consumers. Changing the container's environment configuration or mounts requires recreation. Atomic replacement of a bind-mounted host file can leave the old inode mounted; verify visibility and recreate the affected container if needed. Keep persistent volumes and backups. Before downgrading, configure a direct/saved credential supported by the older image and verify protected requests with correct, wrong and missing credentials.

**Compatibility**

CI covers image builds, authentication and standalone Docker Compose secret mounts for the tested variants. Podman, rootless operation, Podman Compose, Swarm, Kubernetes and GPU acceleration were not tested.

</details>

## Using docker-compose

```bash
cp embed.env.example embed.env
# Edit embed.env as needed, then:
docker compose up -d
docker logs embeddings
```

Example `docker-compose.yml` (already included):

```yaml
services:
  embeddings:
    image: hwdsl2/embeddings-server
    container_name: embeddings
    restart: always
    ports:
      - "8000:8000/tcp"  # For a host-based reverse proxy, change to "127.0.0.1:8000:8000/tcp"
      # - "8001:8001/tcp"  # Reranker API (uncomment if RERANK_ENABLED=true in embed.env)
    volumes:
      - embeddings-data:/var/lib/embeddings
      - ./embed.env:/embed.env:ro

volumes:
  embeddings-data:
    name: embeddings-data
```

> [!NOTE]
> For internet-facing deployments, use a [reverse proxy](#using-a-reverse-proxy) to add HTTPS. Also change `"8000:8000/tcp"` to `"127.0.0.1:8000:8000/tcp"` in `docker-compose.yml`, to prevent direct access to the unencrypted port.

## API reference

The API is compatible with [OpenAI's embeddings endpoint](https://platform.openai.com/docs/api-reference/embeddings). For clients using the OpenAI SDK, configure the base URL and your server's API key:

The `/v1/embeddings` endpoint is served directly by TEI. Supported OpenAI request fields depend on TEI; fields such as `encoding_format`, `dimensions`, `user`, and token-array inputs are upstream-dependent and not documented or tested by this image.

Fresh persistent installations require an API key. Retrieve it for the following examples:

```bash
embed_api_key="$(docker exec embeddings embed_manage --getkey)"

export OPENAI_BASE_URL="http://your_server_ip:8000"
export OPENAI_API_KEY="$embed_api_key"
```

If API key authentication is disabled, omit the `Authorization` header in curl examples. OpenAI SDK clients still require a nonempty key; set `OPENAI_API_KEY=unused`.

### Generate embeddings

```
POST /v1/embeddings
Content-Type: application/json
```

**Parameters:**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `input` | string or array | ✅ | Text to embed. Pass a string for a single input or an array of strings for batch embedding. |
| `model` | string | ✅ | Pass any string (e.g. `text-embedding-ada-002`). The value is accepted for API compatibility; the active model set by `EMBED_MODEL` is always used. |

**Example — single input:**

```bash
curl http://your_server_ip:8000/v1/embeddings \
    -H "Authorization: Bearer $embed_api_key" \
    -H "Content-Type: application/json" \
    -d '{"input": "The quick brown fox", "model": "text-embedding-ada-002"}'
```

**Example — batch input:**

```bash
curl http://your_server_ip:8000/v1/embeddings \
    -H "Authorization: Bearer $embed_api_key" \
    -H "Content-Type: application/json" \
    -d '{"input": ["First sentence", "Second sentence"], "model": "text-embedding-ada-002"}'
```

With API key authentication:

```bash
curl http://your_server_ip:8000/v1/embeddings \
    -H "Authorization: Bearer $embed_api_key" \
    -H "Content-Type: application/json" \
    -d '{"input": "Your text here", "model": "text-embedding-ada-002"}'
```

**Response:**

```json
{
  "object": "list",
  "data": [
    {
      "object": "embedding",
      "embedding": [0.032, -0.018, ...],
      "index": 0
    }
  ],
  "model": "BAAI/bge-small-en-v1.5",
  "usage": { "prompt_tokens": 5, "total_tokens": 5 }
}
```

### Model info

```
GET /info
```

Returns the active model ID, maximum input length, and server version.

```bash
curl http://your_server_ip:8000/info \
    -H "Authorization: Bearer $embed_api_key"
```

### Rerank documents

> Requires `RERANK_ENABLED=true` in your env file. The reranker runs on port 8001 by default.

```
POST /rerank
Content-Type: application/json
```

**Parameters:**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | The search query to rank documents against. |
| `texts` | array of strings | ✅ | The documents to rerank. |
| `raw_scores` | boolean | | If `true`, returns raw cross-encoder scores instead of normalized scores. Default: `false`. |
| `truncate` | boolean | | If `true`, truncates inputs that exceed the model's max length. Default: `true`. |

**Example:**

By default, the reranker uses the embeddings key. If you configured a separate `RERANK_API_KEY`, replace the value below with that key. If reranker authentication is disabled, omit the `Authorization` header.

```bash
rerank_api_key="$embed_api_key"

curl http://your_server_ip:8001/rerank \
    -H "Authorization: Bearer $rerank_api_key" \
    -H "Content-Type: application/json" \
    -d '{
      "query": "What is deep learning?",
      "texts": [
        "Deep learning is a subset of machine learning...",
        "The weather today is sunny with a high of 75°F.",
        "Neural networks are inspired by the human brain."
      ],
      "raw_scores": false
    }'
```

**Response:**

```json
[
  {"index": 0, "score": 0.98},
  {"index": 2, "score": 0.72},
  {"index": 1, "score": 0.01}
]
```

Results are sorted by relevance score (highest first). Use this to re-rank documents retrieved by embeddings similarity search.

### Interactive API docs

An interactive Swagger UI is available at:

```
http://your_server_ip:8000/docs
```

If reranking is enabled, the reranker also has its own interactive docs at:

```
http://your_server_ip:8001/docs
```

## Persistent data

All server data is stored in the Docker volume (`/var/lib/embeddings` inside the container):

```
/var/lib/embeddings/
├── models--BAAI--bge-small-en-v1.5/   # Cached embedding model files
├── models--BAAI--bge-reranker-v2-m3/  # Cached reranker model files (if enabled)
├── .port                # Active port (used by embed_manage)
├── .model               # Active model ID (used by embed_manage)
├── .rerank_model        # Active reranker model (used by embed_manage)
├── .rerank_port         # Active reranker port (used by embed_manage)
└── .server_addr         # Cached server IP (used by embed_manage)
```

Back up the Docker volume to preserve downloaded models. Models range from ~90 MB to ~1.3 GB and are only downloaded once; preserving the volume avoids re-downloading on container recreation.

## Managing the server

Use `embed_manage` inside the running container to inspect and manage the server.

**Show server info:**

```bash
docker exec embeddings embed_manage --showinfo
```

**List recommended models:**

```bash
docker exec embeddings embed_manage --listmodels
```

**List recommended reranker models:**

```bash
docker exec embeddings embed_manage --listrerankers
```

**Pre-download a model:**

```bash
docker exec embeddings embed_manage --pullmodel BAAI/bge-base-en-v1.5
docker exec embeddings embed_manage --pullmodel BAAI/bge-reranker-v2-m3
```

## Switching the model

To change the active model:

1. *(Optional but recommended)* Pre-download the new model while the server is running:
   ```bash
   docker exec embeddings embed_manage --pullmodel BAAI/bge-base-en-v1.5
   ```

2. Update `EMBED_MODEL` in your `embed.env` file (or add `-e EMBED_MODEL=BAAI/bge-base-en-v1.5` to your `docker run` command).

3. Restart the container:
   ```bash
   docker restart embeddings
   ```

**Recommended models:**

| Model | Disk | RAM (approx) | Notes |
|---|---|---|---|
| `BAAI/bge-small-en-v1.5` | ~130 MB | ~250 MB | Fastest; English — **default** |
| `BAAI/bge-base-en-v1.5` | ~440 MB | ~700 MB | Good balance; English |
| `BAAI/bge-large-en-v1.5` | ~1.3 GB | ~2 GB | High accuracy; English |
| `BAAI/bge-m3` | ~570 MB | ~1 GB | Multilingual; cross-lingual retrieval |
| `nomic-ai/nomic-embed-text-v1.5` | ~550 MB | ~1 GB | Multilingual; long context (8192 tokens) |
| `sentence-transformers/all-MiniLM-L6-v2` | ~90 MB | ~200 MB | Very small; fast; popular for semantic search |

> **Tip:** `BAAI/bge-m3` and `nomic-ai/nomic-embed-text-v1.5` are recommended for non-English or multilingual workloads. For English RAG pipelines, `BAAI/bge-base-en-v1.5` offers a good accuracy-to-resource balance.

Models are cached in the `/var/lib/embeddings` Docker volume and only downloaded once. Any HuggingFace model supported by TEI can be used — see the [TEI supported models list](https://huggingface.co/models?pipeline_tag=feature-extraction).

## Reranking

Reranking improves retrieval quality by re-scoring documents with a cross-encoder model. Enable it by setting `RERANK_ENABLED=true` in your env file.

### Quick setup

1. Add to your `embed.env`:
   ```bash
   RERANK_ENABLED=true
   ```

2. Expose port 8001 (add `-p 8001:8001` to your `docker run` command, or uncomment the port in `docker-compose.yml`).

3. Restart the container:
   ```bash
   docker restart embeddings
   ```

The reranker model (`BAAI/bge-reranker-v2-m3`, ~560 MB) is downloaded on first start.

### Operating modes

| Mode | Configuration | Memory (approx) |
|---|---|---|
| Embeddings only (default) | `RERANK_ENABLED` unset | ~250 MB (bge-small) |
| Embeddings + Reranking | `RERANK_ENABLED=true` | ~850 MB (bge-small + bge-reranker-v2-m3) |
| Reranking only | `EMBED_ENABLED=false`, `RERANK_ENABLED=true` | ~600 MB (bge-reranker-v2-m3) |

In **rerank-only mode**, the reranker listens on port 8000 by default (since the embeddings process is disabled), unless `RERANK_PORT` is explicitly set.

### Recommended reranker models

| Model | Disk | RAM (approx) | Notes |
|---|---|---|---|
| `BAAI/bge-reranker-v2-m3` | ~560 MB | ~600 MB | Multilingual; strong accuracy — **default** |
| `BAAI/bge-reranker-base` | ~440 MB | ~500 MB | English; good balance |
| `BAAI/bge-reranker-large` | ~1.3 GB | ~1.5 GB | English; highest accuracy |
| `cross-encoder/ms-marco-MiniLM-L6-v2` | ~90 MB | ~150 MB | Very small; fast; English |

### Using with GatewayCrate

To use the reranker with LiteLLM, including [GatewayCrate](https://github.com/hwdsl2/gatewaycrate), add it as a rerank model in your LiteLLM config:

```yaml
model_list:
  - model_name: rerank
    litellm_params:
      model: huggingface/BAAI/bge-reranker-v2-m3
      api_base: http://embeddings:8001
      api_key: os.environ/RERANK_API_KEY
```

Set `RERANK_API_KEY` in the LiteLLM container environment to the key accepted by your reranker. By default, this is the embeddings key retrieved above; use your separately configured reranker key if applicable. If reranker authentication is disabled, omit the `api_key` entry.

Then call the LiteLLM `/rerank` endpoint, and it will proxy to your self-hosted reranker.

## Securing your server

If your embeddings server is reachable from the public internet — even briefly — apply at minimum these protections. Embedding requests carry your text data, so an unauthenticated endpoint risks both data leakage and compute abuse.

**1. Use an API key.** Fresh installs with a mounted `/var/lib/embeddings` volume auto-generate an API key. Display it with `docker exec embeddings embed_manage --showkey`, or use `docker exec embeddings embed_manage --getkey` in scripts. Existing installs without a key remain open for backward compatibility; set `EMBED_API_KEY` in your `env` file to enable authentication manually. All authenticated requests must include `Authorization: Bearer <key>`. If the reranker is enabled and `RERANK_API_KEY` is unset, it uses the embeddings key.

```bash
# Generate a 32-byte random key
openssl rand -hex 32
```

**2. Bind to localhost when fronted by a reverse proxy.** Replace `-p 8000:8000` with `-p 127.0.0.1:8000:8000` (or change `"8000:8000/tcp"` to `"127.0.0.1:8000:8000/tcp"` in `docker-compose.yml`) so the unencrypted port is not reachable directly from outside the host. If the reranker is enabled, do the same for port `8001`.

**3. Limit request body size at the proxy.** Large batch embedding requests can be memory-intensive; configure your reverse proxy to reject oversized request bodies (e.g. nginx `client_max_body_size 10M;`).

**4. Mind the log level.** Verbose log levels may write input text to logs. Keep the server at `INFO` level or higher on shared systems.

**5. Enable CORS at the proxy if calling from a browser.** The server does not set `Access-Control-Allow-Origin` headers by default; add them at your reverse proxy if you intend to call the API directly from a web page on a different origin.

**6. Consider rate limiting.** Place a rate-limit (e.g. nginx `limit_req_zone`, Caddy `rate_limit`) in front of the server to cap concurrent embedding requests per client IP.

## Using a reverse proxy

For internet-facing deployments, place a reverse proxy in front of the embeddings server to handle HTTPS termination. The server works without HTTPS on a local or trusted network, but HTTPS is recommended when the API endpoint is exposed to the internet.

Use one of the following addresses to reach the embeddings container from your reverse proxy:

- **`embeddings:8000`** — if your reverse proxy runs as a container in the **same Docker network** as the embeddings server (e.g. defined in the same `docker-compose.yml`).
- **`127.0.0.1:8000`** — if your reverse proxy runs **on the host** and port `8000` is published (the default `docker-compose.yml` publishes it).

**Example with [Caddy](https://caddyserver.com/docs/) ([Docker image](https://hub.docker.com/_/caddy))** (automatic TLS via Let's Encrypt, reverse proxy in the same Docker network):

`Caddyfile`:
```
embeddings.example.com {
  reverse_proxy embeddings:8000
}
```

**Example with nginx** (reverse proxy on the host):

```nginx
server {
    listen 443 ssl;
    server_name embeddings.example.com;

    ssl_certificate     /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass         http://127.0.0.1:8000;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }
}
```

## Update Docker image

To update the Docker image and container, first [download](#download) the latest version:

```bash
docker pull hwdsl2/embeddings-server
```

If the Docker image is already up to date, you should see:

```
Status: Image is up to date for hwdsl2/embeddings-server:latest
```

Otherwise, it will download the latest version. Remove and re-create the container:

```bash
docker rm -f embeddings
# Then re-run the docker run command from Quick start with the same volume and port.
```

Your downloaded models are preserved in the `embeddings-data` volume.

## Using with other AI services

Embeddings can be used as the embedding service in a broader self-hosted AI setup.

For full and lightweight Docker Compose stacks, manual `docker run` examples, and voice/RAG/MCP pipeline examples with SpeakCrate, EmbedCrate, GatewayCrate, InferCrate, ParseCrate, and UplinkCrate, see [Self-Hosted AI Stack](https://github.com/hwdsl2/self-hosted-ai-stack).

**Related AI services:**

- **Voice:** [ScribeCrate](https://github.com/hwdsl2/scribecrate), [SpeakCrate](https://github.com/hwdsl2/speakcrate)
- **Documents & search:** [ParseCrate](https://github.com/hwdsl2/parsecrate)
- **Models & gateways:** [InferCrate](https://github.com/hwdsl2/infercrate), [GatewayCrate](https://github.com/hwdsl2/gatewaycrate), [UplinkCrate](https://github.com/hwdsl2/uplinkcrate)

## Usage counts

This image uses public GitHub release asset download counts for anonymous, aggregate usage counts. Counts are approximate and are not unique users or active installs. The image does not send a telemetry payload or use a private collector. It only attempts the best-effort count after the server starts successfully with a mounted `/var/lib/embeddings` volume, and again when that persistent install first runs a different image build. To opt out, set `EMBED_DISABLE_USAGE_COUNTS=1`.

## Technical details

- Base image (amd64): `ghcr.io/huggingface/text-embeddings-inference:cpu-latest` (Debian)
- Base image (arm64): Built from TEI source with ONNX Runtime + Candle backends (Debian)
- Embeddings engine: [Hugging Face TEI](https://github.com/huggingface/text-embeddings-inference) (Rust-based, high-performance)
- API: OpenAI-compatible `/v1/embeddings` endpoint (served directly by TEI; supported fields depend on TEI)
- Reranking: TEI `/rerank` endpoint via a second process loaded with a cross-encoder model
- Data directory: `/var/lib/embeddings` (Docker volume)
- Model storage: HuggingFace Hub format inside the volume — downloaded once, reused on restarts
- Model management: Python (`huggingface_hub`) for pre-download via `embed_manage --pullmodel`

## License

**Note:** The software components inside the pre-built image (such as Hugging Face TEI and its dependencies) are under the respective licenses chosen by their respective copyright holders. As for any pre-built image usage, it is the image user's responsibility to ensure that any use of this image complies with any relevant licenses for all software contained within.

Copyright (C) 2026 Lin Song   
This work is licensed under the [MIT License](https://opensource.org/licenses/MIT).

**Hugging Face Text Embeddings Inference (TEI)** is Copyright (C) Hugging Face, Inc., and is distributed under the [Apache License 2.0](https://github.com/huggingface/text-embeddings-inference/blob/main/LICENSE).

This project is an independent Docker setup for Hugging Face TEI and is not affiliated with, endorsed by, or sponsored by Hugging Face, Inc.
