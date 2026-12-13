[English](../README.md) | [简体中文](README-zh.md) | [繁體中文](README-zh-Hant.md) | [Русский](README-ru.md)

# EmbedCrate

**開源、自託管的文字向量化與重排序 API。**

[![建置狀態](https://github.com/hwdsl2/embedcrate/actions/workflows/main.yml/badge.svg)](https://github.com/hwdsl2/embedcrate/actions/workflows/main.yml) &nbsp;[![Docker Pulls](https://raw.githubusercontent.com/hwdsl2/badges/main/img/docker-pulls-embeddings-server.svg)](https://hub.docker.com/r/hwdsl2/embeddings-server) &nbsp;[![License: MIT](images/license.svg)](https://opensource.org/licenses/MIT)

使用 EmbedCrate 在自己的伺服器上執行文字向量化和重排序服務。由 [Hugging Face Text Embeddings Inference (TEI)](https://github.com/huggingface/text-embeddings-inference) 驅動，提供相容於 OpenAI 的 `/v1/embeddings` API 和可選的 `/rerank` 端點，支援模型設定和持久化快取。

> 本專案原名為 `docker-embeddings`，由 [hwdsl2](https://github.com/hwdsl2) 維護。Docker 映像名稱仍為 `hwdsl2/embeddings-server`。

**功能特性：**

- **相容 OpenAI 的 API：** 透過 `POST /v1/embeddings` 接收相容的 OpenAI SDK 與應用程式發出的嵌入請求。
- **私密的本地處理：** 文字資料留在您的伺服器上，不傳送給第三方
- **重新排序：** 可選的重排序端點（`POST /rerank`）— 啟用交叉編碼器模型對檢索文件重新評分，提升檢索精度
- **嵌入模型：** 支援主流向量化模型：`BAAI/bge-small-en-v1.5`、`BAAI/bge-m3`、`nomic-embed-text-v1.5` 等
- **高效能後端：** 由 [Hugging Face TEI](https://github.com/huggingface/text-embeddings-inference) 驅動 — 基於 Rust 的高效能向量化伺服器
- **離線執行：** 使用預先快取的模型無需網際網路連線 (`EMBED_LOCAL_ONLY`)
- **自動建置：** 透過 [GitHub Actions](https://github.com/hwdsl2/embedcrate/actions) 自動建置並發布

也可作為 [Self-Hosted AI Stack](https://github.com/hwdsl2/self-hosted-ai-stack/blob/main/docs/README-zh-Hant.md) 的一部分使用，一條命令即可部署完整的自託管 AI 技術堆疊。

> 📘 **The Self-Hosted AI Builder’s Guide** 說明如何設定此服務，並將其與其他自架 AI 工具整合。 **電子書現價 $0.99**（[Kindle](https://books2read.com/aiguide?store=amazon)、[Google Play](https://books2read.com/aiguide?store=google)） · [平裝書](https://books2read.com/aiguide?store=amazon-paperback&format=PAPERBACK)

## 快速開始

使用以下指令啟動文字向量化伺服器：

```bash
docker run \
    --name embeddings \
    --restart=always \
    -v embeddings-data:/var/lib/embeddings \
    -p 8000:8000 \
    -d hwdsl2/embeddings-server
```

> [!NOTE]
> 如需對外網路部署，請使用[反向代理](#使用反向代理)來新增 HTTPS。同時，請將上述 `docker run` 指令中的 `-p 8000:8000` 替換為 `-p 127.0.0.1:8000:8000`，以防止從外部直接存取未加密的連接埠。

首次啟動時，預設模型 `BAAI/bge-small-en-v1.5`（約 130 MB）將自動下載並快取。查看日誌確認伺服器已就緒：

```bash
docker logs embeddings
```

看到 "Text embeddings server is ready" 後，產生您的第一個文字向量：

新的持久化安裝需要 API 金鑰。取得金鑰以用於以下範例：

```bash
embed_api_key="$(docker exec embeddings embed_manage --getkey)"
```

```bash
curl http://您的伺服器IP:8000/v1/embeddings \
    -H "Authorization: Bearer $embed_api_key" \
    -H "Content-Type: application/json" \
    -d '{"input": "The quick brown fox", "model": "text-embedding-ada-002"}'
```

**回應：**
```json
{"object":"list","data":[{"object":"embedding","embedding":[0.032,...,-0.017],"index":0}],"model":"BAAI/bge-small-en-v1.5","usage":{"prompt_tokens":5,"total_tokens":5}}
```

## 社群

- 📬 [取得專案更新與免費部署指南](https://selfhostedstack.beehiiv.com/subscribe?utm_campaign=ai-zh-hant)（每月 1–2 封電子郵件；指南為英文 PDF）
- 💬 加入 [r/selfhostedstack](https://www.reddit.com/r/selfhostedstack/) 社群，參與討論與專案展示
- ⭐ 如果你覺得本專案有用，請為儲存庫加星——這能幫助更多人發現它。

<details>
<summary>自託管 VPN 與網路專案</summary>

- [Setup IPsec VPN](https://github.com/hwdsl2/setup-ipsec-vpn/blob/master/README-zh-Hant.md)
- [Docker 上的 IPsec VPN](https://github.com/hwdsl2/docker-ipsec-vpn-server/blob/master/README-zh-Hant.md)
- [WireGuard](https://github.com/hwdsl2/docker-wireguard/blob/main/docs/README-zh-Hant.md)
- [OpenVPN](https://github.com/hwdsl2/docker-openvpn/blob/main/docs/README-zh-Hant.md)
- [Headscale](https://github.com/hwdsl2/docker-headscale/blob/main/docs/README-zh-Hant.md)

</details>

## 系統需求

- 已安裝 Docker 的 Linux 伺服器（本地或雲端）
- 支援的架構：`amd64`（x86_64）、`arm64`（aarch64，如 AWS Graviton、Apple Silicon 虛擬機）
- 最低記憶體：預設 `BAAI/bge-small-en-v1.5` 模型約需 250 MB 可用記憶體（請參閱[模型清單](#切換模型)）
- 首次啟動需要網際網路連線以下載模型（之後模型將快取在本地）。使用預先快取的模型並設定 `EMBED_LOCAL_ONLY=true` 時不需要網路連線。

如需對外網路部署，請參閱[使用反向代理](#使用反向代理)以啟用 HTTPS。

## 下載

從 [Docker Hub](https://hub.docker.com/r/hwdsl2/embeddings-server/) 取得可信賴的建置版本：

```bash
docker pull hwdsl2/embeddings-server
```

也可從 [Quay.io](https://quay.io/repository/hwdsl2/embeddings-server) 下載：

```bash
docker pull quay.io/hwdsl2/embeddings-server
docker image tag quay.io/hwdsl2/embeddings-server hwdsl2/embeddings-server
```

支援平台：`linux/amd64`、`linux/arm64`。

## 環境變數

所有變數均為選填。掛載 `/var/lib/embeddings` 資料卷的新安裝會自動產生 Bearer 令牌。沒有金鑰的既有安裝會保持開放以相容舊行為。

此 Docker 映像使用以下變數，可在 `env` 檔案中宣告（參見[範例](../embed.env.example)）：

| 變數 | 說明 | 預設值 |
|---|---|---|
| `EMBED_MODEL` | 用於向量化的 HuggingFace 模型 ID。請參閱[模型清單](#切換模型)。 | `BAAI/bge-small-en-v1.5` |
| `EMBED_PORT` | API 的 HTTP 連接埠（1–65535）。 | `8000` |
| `EMBED_API_KEY` | 選填的 Bearer 權杖。新持久化安裝會自動產生。設定後所有 API 請求須包含 `Authorization: Bearer <key>`。明確設定為空可停用驗證。 | 新持久化安裝自動產生 |
| `EMBED_HF_TOKEN` | 用於存取私有或受限模型的 HuggingFace Hub 權杖。公開模型無需此項。 | *（未設定）* |
| `EMBED_LOCAL_ONLY` | 設為任意非空值（如 `true`）時，停用所有 HuggingFace 模型下載。適用於預先快取模型的離線或隔離網路部署。 | *（未設定）* |
| `EMBED_ENABLED` | 設為 `false` 可停用向量化程序（用於僅重排序模式）。 | `true` |
| `RERANK_ENABLED` | 設為 `true` 可啟用重排序伺服器（在獨立連接埠執行交叉編碼器模型）。 | *（未設定）* |
| `RERANK_MODEL` | 用於重排序的 HuggingFace 交叉編碼器模型 ID。請參閱[重排序模型](#重排序)。 | `BAAI/bge-reranker-v2-m3` |
| `RERANK_PORT` | 重排序 API 的 HTTP 連接埠。如向量化已停用，則預設為 `8000`。 | `8001` |
| `RERANK_API_KEY` | 重排序的選填 Bearer 權杖。未設定時回退到 `EMBED_API_KEY`。明確設定為空可停用重排序驗證。 | *（回退到 `EMBED_API_KEY`）* |
| `EMBED_DISABLE_USAGE_COUNTS` | 設為 `1` 可停用匿名彙總使用計數。 | *（未設定）* |

**注：** 在 `env` 檔案中，值可用單引號括起，例如 `VAR='value'`。`=` 兩側不要有空格。若更改 `EMBED_PORT`，請相應更新 `docker run` 指令中的 `-p` 參數。

使用 `env` 檔案的範例：

```bash
cp embed.env.example embed.env
# 編輯 embed.env 設定您的參數，然後：
docker run \
    --name embeddings \
    --restart=always \
    -v embeddings-data:/var/lib/embeddings \
    -v ./embed.env:/embed.env:ro \
    -p 8000:8000 \
    -d hwdsl2/embeddings-server
```

`env` 檔案以掛載方式傳入容器，每次重新啟動時自動生效，無需重建容器。

<details>
<summary>也可透過 <code>--env-file</code> 傳入</summary>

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

<a id="secret-files"></a>

## 金鑰檔案

可透過 `EMBED_API_KEY_FILE`、`RERANK_API_KEY_FILE`、`EMBED_HF_TOKEN_FILE` 從掛載檔案讀取嵌入金鑰、重排器金鑰和 Hugging Face 權杖。未設定這些輸入時，既有設定維持不變。

請使用相容映像檔及可讀、非空的檔案。對應的直接變數必須完全不設定，包括容器設定或掛載 env 檔案中的空值賦值。請參閱[Compose 範例](examples/compose.secrets.yml)，並在變更憑證來源前展開下方的說明。

檔案來源的驗證金鑰不會儲存在資料卷中。停用檔案模式或降級前，請先設定另一種受支援的憑證來源，以免恢復舊版無驗證行為。

<details>
<summary>設定、輪換與回復舊版</summary>

**設定**

掛載 env 檔案保持原有優先順序。若同時設定對應的直接變數和檔案輸入（即使直接變數為空），或指定空路徑、無效檔案，啟動會在寫入憑證或設定之前終止。

注：若對應直接變數來自 `-e` 或 Compose `environment`，請移除該賦值並重建容器。另一種做法是刪除繫結掛載的 `embed.env` 中的直接賦值，在對應 `_FILE` 變數的賦值前加入相應的 `unset` 命令（例如 `unset EMBED_API_KEY`），確認容器能看到更新後的檔案再重新啟動。此命令適用於由 shell 讀取執行的繫結掛載檔案；Docker `--env-file` 和 Compose `env_file` 不會執行 shell 命令。容器設定中的舊憑證仍會保留，直到重建容器。

檔案必須可讀、非空且為一般檔案；允許指向一般檔案的符號連結，路徑可含空格。僅移除結尾的 LF/CRLF 序列；拒絕內部換行、單獨 CR、NUL 及其他控制字元。Bearer 權杖僅允許 ASCII 字母、數字及 `-._~+/`，結尾可帶 `=` 填補字元。不會變更來源檔案權限或擁有者。

使用[可選 Compose secret 覆寫檔案](examples/compose.secrets.yml)，明確設定 `SECRET_FILE_IMAGE` 為相容映像檔、`SECRET_FILE_PATH` 為主機金鑰路徑，並移除直接金鑰賦值。先合併現有 Compose 檔案執行 `config`，檢查後僅重建受影響的服務，保留專案名稱和資料卷。舊映像檔可能忽略新輸入；可選的本機 CPU 建置方法見[英文說明](../README.md#secret-files)。ARM64 部署請使用 `-f Dockerfile.arm64` 建置並選擇相容 ARM64 的映像檔。

**憑證儲存**

檔案來源的驗證金鑰不會寫入持久化的 `.api_key`；原有金鑰保留，移除檔案模式後可能重新生效。管理命令讀取 `/run/embeddings-secrets` 中權限為 0600 的啟動快照，目錄權限為 0700。快照在啟動時替換或清除；來源檔案修改或刪除不會改變所回報的執行中金鑰。注：`/run` 不保證位於記憶體中，資料卷備份不包含此執行狀態。

重排器檔案屬於明確來源，不會被嵌入金鑰的後備值覆蓋。未設定重排器金鑰時仍繼承嵌入金鑰；直接設定為空仍停用重排驗證。`--getkey` 僅回報嵌入金鑰，不回報另外設定的重排金鑰。HF 權杖快照也供模型下載命令使用。

注：檔案模式需要可寫入的私有執行目錄。替換 `/run` 或使用唯讀根檔案系統時，請按服務 UID 準備權限為 0700 的快照目錄。

上游程序仍可能透過環境變數或參數接收金鑰；`_FILE` 不提供加密。

請在容器資料之外，另外備份外部金鑰來源。

**輪換與回復舊版**

輪換在啟動時生效。確認容器能看到新內容後重新啟動，並更新相關用戶端使用的憑證；容器環境設定或掛載變更需要重建容器。原子替換主機繫結檔案可能保留舊 inode，此時需重建受影響的容器。降級前先設定舊映像檔支援的直接或已儲存憑證，並驗證正確、錯誤和缺少憑證的受保護請求。保留資料卷和備份。

**相容性**

CI 已針對受測映像檔變體完成映像檔建置、身分驗證及獨立 Docker Compose 金鑰掛載檢查。未驗證 Podman、rootless 模式（容器引擎以一般使用者身分執行）、Podman Compose、Swarm、Kubernetes 或 GPU 加速。

</details>

## 使用 docker-compose

```bash
cp embed.env.example embed.env
# 依需求編輯 embed.env，然後：
docker compose up -d
docker logs embeddings
```

範例 `docker-compose.yml`（已包含在專案中）：

```yaml
services:
  embeddings:
    image: hwdsl2/embeddings-server
    container_name: embeddings
    restart: always
    ports:
      - "8000:8000/tcp"  # 若使用主機反向代理，改為 "127.0.0.1:8000:8000/tcp"
      # - "8001:8001/tcp"  # 重排序 API（如在 embed.env 中設定 RERANK_ENABLED=true 則取消註解）
    volumes:
      - embeddings-data:/var/lib/embeddings
      - ./embed.env:/embed.env:ro

volumes:
  embeddings-data:
    name: embeddings-data
```

> [!NOTE]
> 如需對外網路部署，請使用[反向代理](#使用反向代理)啟用 HTTPS。同時，請將 `docker-compose.yml` 中的 `"8000:8000/tcp"` 改為 `"127.0.0.1:8000:8000/tcp"`，以防止未加密連接埠被直接存取。

## API 參考

此 API 與 [OpenAI Embeddings 端點](https://platform.openai.com/docs/api-reference/embeddings)相容。使用 OpenAI SDK 的用戶端需設定 API 基礎 URL 和自架伺服器的 API 金鑰：

`/v1/embeddings` 端點由 TEI 直接提供。支援的 OpenAI 請求欄位取決於 TEI；`encoding_format`、`dimensions`、`user` 和 token 陣列輸入等欄位依賴上游實作，本映像未對其進行文件說明或測試。

新的持久化安裝需要 API 金鑰。取得金鑰以用於以下範例：

```bash
embed_api_key="$(docker exec embeddings embed_manage --getkey)"

export OPENAI_BASE_URL="http://您的伺服器IP:8000"
export OPENAI_API_KEY="$embed_api_key"
```

如果已停用 API 金鑰驗證，請省略 curl 範例中的 `Authorization` 標頭。OpenAI SDK 用戶端仍要求提供非空金鑰；此時請設定 `OPENAI_API_KEY=unused`。

### 產生文字向量

```
POST /v1/embeddings
Content-Type: application/json
```

**參數：**

| 參數 | 類型 | 必填 | 說明 |
|---|---|---|---|
| `input` | 字串或陣列 | ✅ | 待向量化的文字。傳入字串表示單筆輸入，傳入字串陣列表示批次輸入。 |
| `model` | 字串 | ✅ | 傳入任意字串（如 `text-embedding-ada-002`）。該值僅用於 API 相容性，實際上一律使用 `EMBED_MODEL` 指定的模型。 |

**範例 — 單筆輸入：**

```bash
curl http://您的伺服器IP:8000/v1/embeddings \
    -H "Authorization: Bearer $embed_api_key" \
    -H "Content-Type: application/json" \
    -d '{"input": "The quick brown fox", "model": "text-embedding-ada-002"}'
```

**範例 — 批次輸入：**

```bash
curl http://您的伺服器IP:8000/v1/embeddings \
    -H "Authorization: Bearer $embed_api_key" \
    -H "Content-Type: application/json" \
    -d '{"input": ["第一句話", "第二句話"], "model": "text-embedding-ada-002"}'
```

使用 API 金鑰驗證：

```bash
curl http://您的伺服器IP:8000/v1/embeddings \
    -H "Authorization: Bearer $embed_api_key" \
    -H "Content-Type: application/json" \
    -d '{"input": "您的文字內容", "model": "text-embedding-ada-002"}'
```

**回應：**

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

### 模型資訊

```
GET /info
```

返回目前使用的模型 ID、最大輸入長度和伺服器版本。

```bash
curl http://您的伺服器IP:8000/info \
    -H "Authorization: Bearer $embed_api_key"
```

### 重排序文件

> 需要在 env 檔案中設定 `RERANK_ENABLED=true`。重排序服務預設執行在連接埠 8001。

```
POST /rerank
Content-Type: application/json
```

**參數：**

| 參數 | 類型 | 必填 | 說明 |
|---|---|---|---|
| `query` | 字串 | ✅ | 用於對文件進行排序的搜尋查詢。 |
| `texts` | 字串陣列 | ✅ | 待重排序的文件。 |
| `raw_scores` | 布林值 | | 如為 `true`，回傳原始交叉編碼器分數而非歸一化分數。預設：`false`。 |
| `truncate` | 布林值 | | 如為 `true`，截斷超出模型最大長度的輸入。預設：`true`。 |

**範例：**

預設情況下，重排序服務使用 embeddings 金鑰。如果您另外設定了 `RERANK_API_KEY`，請將以下變數的值替換為該金鑰。如果已停用重排序驗證，請省略 Authorization 標頭。

```bash
rerank_api_key="$embed_api_key"

curl http://您的伺服器IP:8001/rerank \
    -H "Authorization: Bearer $rerank_api_key" \
    -H "Content-Type: application/json" \
    -d '{
      "query": "什麼是深度學習？",
      "texts": [
        "深度學習是機器學習的一個子集...",
        "今天天氣晴朗，最高氣溫 25°C。",
        "神經網路的靈感來自人腦。"
      ],
      "raw_scores": false
    }'
```

**回應：**

```json
[
  {"index": 0, "score": 0.98},
  {"index": 2, "score": 0.72},
  {"index": 1, "score": 0.01}
]
```

結果按相關性分數降序排列（最高分在前）。可用於對向量相似性搜尋回傳的文件進行二次排序。

### 互動式 API 文件

可在以下網址存取互動式 Swagger UI：

```
http://您的伺服器IP:8000/docs
```

如啟用了重排序，重排序服務也有其獨立的互動式文件：

```
http://您的伺服器IP:8001/docs
```

## 持久化資料

所有伺服器資料儲存在 Docker 資料卷（容器內的 `/var/lib/embeddings`）中：

```
/var/lib/embeddings/
├── models--BAAI--bge-small-en-v1.5/   # 已快取的向量化模型檔案
├── models--BAAI--bge-reranker-v2-m3/  # 已快取的重排序模型檔案（如已啟用）
├── .port                # 目前連接埠（供 embed_manage 使用）
├── .model               # 目前模型 ID（供 embed_manage 使用）
├── .rerank_model        # 目前重排序模型（供 embed_manage 使用）
├── .rerank_port         # 目前重排序連接埠（供 embed_manage 使用）
└── .server_addr         # 已快取的伺服器 IP（供 embed_manage 使用）
```

請備份 Docker 資料卷以保留已下載的模型。模型大小從約 90 MB 到約 1.3 GB 不等，僅需下載一次；保留資料卷可避免重建容器時重新下載。

## 管理伺服器

在執行中的容器內使用 `embed_manage` 來檢視和管理伺服器。

**顯示伺服器資訊：**

```bash
docker exec embeddings embed_manage --showinfo
```

**列出推薦模型：**

```bash
docker exec embeddings embed_manage --listmodels
```

**列出推薦重排序模型：**

```bash
docker exec embeddings embed_manage --listrerankers
```

**預先下載模型：**

```bash
docker exec embeddings embed_manage --pullmodel BAAI/bge-base-en-v1.5
docker exec embeddings embed_manage --pullmodel BAAI/bge-reranker-v2-m3
```

## 切換模型

要更換使用中的模型：

1. *（選填但建議）* 在伺服器執行中預先下載新模型：
   ```bash
   docker exec embeddings embed_manage --pullmodel BAAI/bge-base-en-v1.5
   ```

2. 在 `embed.env` 檔案中更新 `EMBED_MODEL`（或在 `docker run` 指令中加入 `-e EMBED_MODEL=BAAI/bge-base-en-v1.5`）。

3. 重新啟動容器：
   ```bash
   docker restart embeddings
   ```

**推薦模型：**

| 模型 | 磁碟空間 | 記憶體（約） | 說明 |
|---|---|---|---|
| `BAAI/bge-small-en-v1.5` | ~130 MB | ~250 MB | 最快；英語 — **預設** |
| `BAAI/bge-base-en-v1.5` | ~440 MB | ~700 MB | 良好平衡；英語 |
| `BAAI/bge-large-en-v1.5` | ~1.3 GB | ~2 GB | 高精度；英語 |
| `BAAI/bge-m3` | ~570 MB | ~1 GB | 多語言；跨語言檢索 |
| `nomic-ai/nomic-embed-text-v1.5` | ~550 MB | ~1 GB | 多語言；長上下文（8192 tokens） |
| `sentence-transformers/all-MiniLM-L6-v2` | ~90 MB | ~200 MB | 體積最小；速度快；適合語意搜尋 |

> **提示：** 對於非英語或多語言使用情境，推薦使用 `BAAI/bge-m3` 或 `nomic-ai/nomic-embed-text-v1.5`。對於英語 RAG 場景，`BAAI/bge-base-en-v1.5` 在精度與資源之間取得了良好平衡。

模型快取在 `/var/lib/embeddings` Docker 資料卷中，僅需下載一次。任何 TEI 支援的 HuggingFace 模型均可使用，參見 [TEI 支援的模型清單](https://huggingface.co/models?pipeline_tag=feature-extraction)。

## 重排序

重排序透過交叉編碼器模型對文件重新評分，從而提升檢索品質。在 env 檔案中設定 `RERANK_ENABLED=true` 即可啟用。

### 快速設定

1. 在 `embed.env` 中新增：
   ```bash
   RERANK_ENABLED=true
   ```

2. 開放連接埠 8001（在 `docker run` 指令中新增 `-p 8001:8001`，或在 `docker-compose.yml` 中取消註解該連接埠）。

3. 重新啟動容器：
   ```bash
   docker restart embeddings
   ```

重排序模型（`BAAI/bge-reranker-v2-m3`，約 560 MB）將在首次啟動時下載。

### 執行模式

| 模式 | 設定 | 記憶體（約） |
|---|---|---|
| 僅向量化（預設） | `RERANK_ENABLED` 未設定 | ~250 MB (bge-small) |
| 向量化 + 重排序 | `RERANK_ENABLED=true` | ~850 MB (bge-small + bge-reranker-v2-m3) |
| 僅重排序 | `EMBED_ENABLED=false`, `RERANK_ENABLED=true` | ~600 MB (bge-reranker-v2-m3) |

在**僅重排序模式**下，重排序服務預設監聽連接埠 8000（因為向量化程序已停用），除非明確設定了 `RERANK_PORT`。

### 推薦重排序模型

| 模型 | 磁碟空間 | 記憶體（約） | 說明 |
|---|---|---|---|
| `BAAI/bge-reranker-v2-m3` | ~560 MB | ~600 MB | 多語言；精度高 — **預設** |
| `BAAI/bge-reranker-base` | ~440 MB | ~500 MB | 英語；良好平衡 |
| `BAAI/bge-reranker-large` | ~1.3 GB | ~1.5 GB | 英語；最高精度 |
| `cross-encoder/ms-marco-MiniLM-L6-v2` | ~90 MB | ~150 MB | 體積最小；速度快；英語 |

### 與 GatewayCrate 搭配使用

要將重排序服務與 LiteLLM（包括 [GatewayCrate](https://github.com/hwdsl2/gatewaycrate)）搭配使用，請在 LiteLLM 設定中新增重排序模型：

```yaml
model_list:
  - model_name: rerank
    litellm_params:
      model: huggingface/BAAI/bge-reranker-v2-m3
      api_base: http://embeddings:8001
      api_key: os.environ/RERANK_API_KEY
```

在 LiteLLM 容器的環境變數中，將 `RERANK_API_KEY` 設為重排序服務接受的金鑰。預設使用上面取得的 embeddings 金鑰；如果已另外設定重排序金鑰，則使用該金鑰。如果已停用重排序驗證，請省略 `api_key` 設定項目。

然後呼叫 LiteLLM 的 `/rerank` 端點，它將代理轉發到您的自架重排序服務。

## 保護你的伺服器

如果你的向量化伺服器可從公用網際網路存取 —— 即使只是短暫可達 —— 也請至少採取以下保護措施。向量化請求攜帶你的文字資料，未做身分驗證的介面會同時面臨資料洩露和運算資源濫用的風險。

**1. 使用 API 金鑰。** 掛載 `/var/lib/embeddings` 資料卷的新安裝會自動產生 API 金鑰。可用 `docker exec embeddings embed_manage --showkey` 查看；腳本中可用 `docker exec embeddings embed_manage --getkey`。沒有金鑰的既有安裝會保持開放以相容舊行為；也可以在 `env` 檔案中設定 `EMBED_API_KEY` 手動啟用驗證。所有已驗證請求必須包含 `Authorization: Bearer <key>`。如果啟用了重排序且未設定 `RERANK_API_KEY`，它會使用 embeddings 金鑰。

```bash
# 產生 32 位元組的隨機金鑰
openssl rand -hex 32
```

**2. 在反向代理後方時繫結到 localhost。** 將 `-p 8000:8000` 替換為 `-p 127.0.0.1:8000:8000`（或在 `docker-compose.yml` 中將 `"8000:8000/tcp"` 改為 `"127.0.0.1:8000:8000/tcp"`），使未加密連接埠無法從主機外部直接存取。如果啟用了重排序，連接埠 `8001` 也做同樣處理。

**3. 在代理處限制請求主體大小。** 大批次向量化請求可能消耗大量記憶體；設定反向代理以拒絕過大的請求主體（例如 nginx `client_max_body_size 10M;`）。

**4. 注意日誌等級。** 詳細的日誌等級可能會將輸入文字寫入日誌。在共用系統上請保持 `INFO` 等級或更高。

**5. 瀏覽器呼叫時在代理處啟用 CORS。** 本伺服器預設不設定 `Access-Control-Allow-Origin` 回應標頭；若需在不同來源的網頁中直接呼叫本 API，請在反向代理處新增 CORS 標頭。

**6. 考慮限流。** 在伺服器前部署限流（如 nginx `limit_req_zone`、Caddy `rate_limit`），限制每個用戶端 IP 的並行向量化請求數。

## 使用反向代理

如需對外網路部署，可在向量化伺服器前置反向代理處理 HTTPS 終止。在本地或可信賴的網路中使用無需 HTTPS，但將 API 端點暴露在公開網路時建議啟用 HTTPS。

從反向代理存取向量化容器時使用以下地址之一：

- **`embeddings:8000`** — 若反向代理作為容器執行在與向量化伺服器**相同的 Docker 網路**中（例如定義在同一個 `docker-compose.yml` 中）。
- **`127.0.0.1:8000`** — 若反向代理執行在**主機上**且連接埠 `8000` 已發布（預設 `docker-compose.yml` 會發布該連接埠）。

**使用 [Caddy](https://caddyserver.com/docs/)（[Docker 映像](https://hub.docker.com/_/caddy)）的範例**（自動 Let's Encrypt TLS，反向代理在相同的 Docker 網路中）：

`Caddyfile`：
```
embeddings.example.com {
  reverse_proxy embeddings:8000
}
```

**使用 nginx 的範例**（反向代理執行在主機上）：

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

## 更新 Docker 映像

如需更新 Docker 映像和容器，首先[下載](#下載)最新版本：

```bash
docker pull hwdsl2/embeddings-server
```

若映像已是最新版本，您將看到：

```
Status: Image is up to date for hwdsl2/embeddings-server:latest
```

否則將下載最新版本。刪除並重新建立容器：

```bash
docker rm -f embeddings
# 然後使用相同的資料卷和連接埠重新執行快速開始中的 docker run 指令。
```

您下載的模型將保留在 `embeddings-data` 資料卷中。

## 與其他 AI 服務搭配使用

Embeddings 可作為更廣泛的自託管 AI 設定中的嵌入服務。

如需完整和輕量級 Docker Compose 技術堆疊、手動 `docker run` 範例，以及結合 SpeakCrate、EmbedCrate、GatewayCrate、InferCrate、ParseCrate 和 UplinkCrate 的語音/RAG/MCP 流水線範例，請參閱 [Self-Hosted AI Stack](https://github.com/hwdsl2/self-hosted-ai-stack/blob/main/docs/README-zh-Hant.md)。

**相關 AI 服務：**

- **語音：** [ScribeCrate](https://github.com/hwdsl2/scribecrate/blob/main/docs/README-zh-Hant.md)、[SpeakCrate](https://github.com/hwdsl2/speakcrate/blob/main/docs/README-zh-Hant.md)
- **文件與檢索：** [ParseCrate](https://github.com/hwdsl2/parsecrate/blob/main/docs/README-zh-Hant.md)
- **模型與閘道：** [InferCrate](https://github.com/hwdsl2/infercrate/blob/main/docs/README-zh-Hant.md)、[GatewayCrate](https://github.com/hwdsl2/gatewaycrate/blob/main/docs/README-zh-Hant.md)、[UplinkCrate](https://github.com/hwdsl2/uplinkcrate/blob/main/docs/README-zh-Hant.md)

## 使用計數

此映像使用公開的 GitHub Release 資源下載次數進行匿名彙總使用計數。計數是近似值，不代表唯一使用者或活躍安裝。映像不會傳送遙測負載，也不會使用私有收集器。僅當伺服器成功啟動且掛載了 `/var/lib/embeddings` 卷後，才會以盡力而為方式計數；當該持久化安裝首次執行不同映像建置時，也會再次計數。若要退出，請設定 `EMBED_DISABLE_USAGE_COUNTS=1`。

## 技術細節

- 基礎映像（amd64）：`ghcr.io/huggingface/text-embeddings-inference:cpu-latest`（Debian）
- 基礎映像（arm64）：從 TEI 原始碼編譯，使用 ONNX Runtime + Candle 後端（Debian）
- 向量化引擎：[Hugging Face TEI](https://github.com/huggingface/text-embeddings-inference)（基於 Rust，高效能）
- API：OpenAI 相容的 `/v1/embeddings` 端點（由 TEI 直接提供；支援的欄位取決於 TEI）
- 重排序：TEI `/rerank` 端點，透過載入交叉編碼器模型的第二個程序提供
- 資料目錄：`/var/lib/embeddings`（Docker 資料卷）
- 模型儲存：HuggingFace Hub 格式，儲存在資料卷中——下載一次，重新啟動後繼續使用
- 模型管理：Python（`huggingface_hub`）透過 `embed_manage --pullmodel` 預先下載

## 授權條款

**注：** 預建映像中包含的軟體元件（如 Hugging Face TEI 及其相依項目）均受各自版權持有者所選授權條款約束。使用預建映像時，使用者有責任確保其使用方式符合映像內所有軟體的相關授權條款要求。

版權所有 (C) 2026 Lin Song   
本作品採用 [MIT 授權條款](https://opensource.org/licenses/MIT)授權。

**Hugging Face Text Embeddings Inference (TEI)** 版權歸 Hugging Face, Inc. 所有，依據 [Apache 授權條款 2.0](https://github.com/huggingface/text-embeddings-inference/blob/main/LICENSE) 分發。

本專案是 Hugging Face TEI 的獨立 Docker 封裝，與 Hugging Face, Inc. 無關聯，未獲其背書或贊助。
