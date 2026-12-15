# API Proxy 容器化部署指南

本專案是一個專為 VS Code Copilot / Claude 轉發到自建 API 端點（如 NewAPI / Databricks）的中轉代理服務，已針對 SSE 即時串流直通、標頭清洗與工具呼叫協議完成優化。

---

## 檔案清單
* `.github/workflows/docker-publish.yml`：GitHub Actions 自動編譯並發佈容器映像檔至 GHCR (`linux/amd64`, `linux/arm64`)
* `Dockerfile`：Node.js 20 輕量化映像檔建置檔
* `.dockerignore`：排除無須打入映像檔的本機檔案
* `docker-compose.yml`：適用於 Portainer Stacks 的 Docker Compose 容器配置（使用預編譯映像檔並連接現有虛擬網路）
* `package.json`：專案依賴定義
* `server.js`：核心代理程式（純環境變數驅動，無任何硬編碼敏感網址）

---

## GitHub 自動編譯容器映像檔 (GHCR)

本專案已內建 GitHub Actions 工作流程（`.github/workflows/docker-publish.yml`）：
1. 當程式碼推送到 `main` 分支、推送 `v*` 標籤，或在 GitHub **Actions** 頁面手動觸發 (`workflow_dispatch`) 時，會自動建置 `linux/amd64` 與 `linux/arm64` 多架構容器映像檔。
2. 映像檔會自動發佈至 GitHub Container Registry：`ghcr.io/<你的GitHub帳號>/api-proxy:latest`（帳號需為全小寫）。
3. **權限注意**：首次發佈後，若希望 Portainer 免帳密直接拉取映像檔，請到 GitHub 該 Package 的 **Package settings** -> **Change visibility** 將其設為 **Public**（或在 Portainer 的 **Registries** 新增 GitHub PAT 認證）。

---

## 環境變數說明

| 變數名稱 | 必填 | 說明 | 範例 |
|---|:---:|---|---|
| `IMAGE_NAME` | 否 | 容器映像檔位址（預設 `ghcr.io/impasser/api-proxy:latest`） | `ghcr.io/yourname/api-proxy:latest` |
| `DOCKER_NETWORK` | 否 | Portainer 中現有的虛擬網路名稱（預設 `vnet`） | `my-existing-net` |
| `TARGET_URL` | **是** | 目標上游 API 端點位址（尾端斜線會自動忽略） | `https://your-api-domain.com` 或 `http://new-api:3000` |
| `ALLOWED_DOMAIN` | 否 | 網域名稱白名單限制（留空則不限制，開放所有 Host） | `api.example.com` |
| `HOST_PORT` | 否 | 對外映射的主機端口（預設 `8080`） | `8080` |
| `PORT` | 否 | 容器內部監聽端口（預設 `8080`） | `8080` |
| `MODEL_ALIASES` | 否 | 模型名稱別名對應 | `gpt-4o:claude-3-5-sonnet:high` |
| `ENABLE_TOOL_SEARCH` | 否 | 是否保留 Responses API 的 `tool_search` 工具（預設 `true` 原樣透傳；設為 `false` 則過濾 `tool_search` 與 `defer_loading`） | `true` / `false` |
| `DEBUG_LOG` | 否 | 是否輸出除錯詳細結構記錄 | `false` / `true` |

---

## Portainer Community Stacks 部署步驟

### 方式 1：Portainer Stacks (推薦)
1. 確認 Portainer 中目標虛擬網路的名稱（例如 `vnet`、`1panel-network` 或自建的 bridge 網路）。
2. 在 Portainer 中點擊 **Stacks** -> **Add stack**，選擇 **Web editor**。
3. 貼上本專案的 `docker-compose.yml` 內容。
4. 在下方的 **Environment variables**（或直接修改 YAML 內容）設定參數：
   - `IMAGE_NAME`：你的 GHCR 映像檔位址（例如 `ghcr.io/<你的GitHub帳號>/api-proxy:latest`）
   - `DOCKER_NETWORK`：Portainer 裡現有的虛擬網路名稱（例如 `vnet`）
   - `TARGET_URL`：上游 API 位址（例如 `http://new-api:3000`）
   - 其他自訂參數（如 `MODEL_ALIASES`、`ALLOWED_DOMAIN`、`DEBUG_LOG` 等）
5. 點擊 **Deploy the stack** 即可啟動。

### 方式 2：命令列拉取啟動
1. 設定好環境變數後啟動：
   ```bash
   docker compose up -d
   ```
2. 查看日誌：
   ```bash
   docker logs -f api-proxy
   ```
