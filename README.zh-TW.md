<!-- markdownlint-disable MD033 -->

# Relay Kit

**跨裝置、多工具的接力儀式，讓 context 在換機器、換工具、開新 session 之間不斷線。**

[English](README.md)

Session 會結束，工作不會。Relay Kit 補的是中間那段斷層：離開前唯讀巡檢、收工時有邊界地存檔寫日記、把只活在對話裡的脈絡寫下來，以及坐回另一台電腦時接回進度。

工作和家裡兩台電腦來回切換，或同時混用 Claude Code、Codex、Antigravity、Cursor、Orca 時，這套流程最有用。

---

## 問題在哪

**接手的人看不到你的對話，他只讀得到磁碟上的檔案。**

你在這個 session 累積的東西其實分成兩層，只有一半撐得過 session 結束：

| | 活在哪 | 撐得過 session 結束嗎 |
| :-- | :-- | :-- |
| **持久層**——commit、計劃書、README、筆記 | 磁碟上 | 會。指路徑就好，不要整段複製。 |
| **揮發層**——拍板的決策、還沒解的問題、已經證實走不通的路 | 只在對話裡 | **不會，直接蒸發。** |

痛苦的交接多半重複同一個劇本：揮發層不見了，下一個 session 把定案的決策重吵一次，或者再撞一次早就確認走不通的死路。

而且問題通常在**離開這台電腦那端**就已經種下——commit 了沒 push、服務還佔著 port、`PLAN.md` 剛好撞到 `.gitignore` 沒進版控、計劃書早就跟程式對不上。等你發現的時候，人已經坐在另一台電腦前。

```mermaid
flowchart TB
    C["這次對話"] --> V["<b>揮發層</b><br/>決策 · 未解問題 · 死路"]
    C --> D["<b>持久層</b><br/>git · 計劃書 · 筆記"]
    V -->|session 一結束| X["永久消失"]
    V -->|<b>/handoff</b> 榨出來寫下| N["磁碟上的交棒帖"]
    D -->|本來就在磁碟上| P["只給路徑，不複製內容"]
    N --> R["接手方兩邊都讀得到"]
    P --> R
    style X stroke-dasharray: 4 4
```

---

## 核心儀式與配套 Skill

三個**純唯讀**核心儀式，加上一個明確授權後才寫入的**收工編排器**：

| 儀式 | 性質 | 什麼時候用 | 做什麼 |
| :-- | :-- | :-- | :-- |
| **`/afk`** | 純唯讀 | 離開這台機器前想先確認現況 | 零風險離機巡檢，開頭給三級離機結論（也支援趕時間精簡模式）：查未 push commit、未 commit 改動、執行中服務、計劃書漂移與跨機待驗缺口。絕不動手改任何東西。 |
| **`/closeout`** | 明確授權收工（`full`／`-mini`） | 結束今天的工作，或只把目前這個 session 收尾存檔 | 分兩階段：階段 A 巡檢並備妥項目（獲明確授權時直接執行快轉 Git 保存與事實日記）；階段 B 把需要你拍板的項目集中問一次。`-mini` 只動當前 session 範圍，不掃並行工作。 |
| **`/handoff`** | 唯讀（僅寫交棒帖） | 換工具、換模型，或 context 太長要開新 session | 把揮發層榨出來，寫成一份去敏、冷啟就讀得懂的交棒帖，持久層只指路徑。支援並行工作樹的 session 範圍模式，預設只印最適用的一種版本。 |
| **`/yourturn`** | 唯讀同步＋行動分流 | 坐回另一台電腦時 | 安全快轉同步，中斷可重接，並把待辦互斥分流成「這台能做／另一台或雲端／只需人工操作／待你決定」，同一項不重複列。 |

另外附兩個配套 skill：
- **`/journal`**——**預設改為事實模式**：直接依已確認的對話證據與今日 commit 生成結構化日記（`Worklog` 三欄表、`What got done` 狀態標記與 YAML frontmatter）；要跑原本的 7 題反思問答就打 **`/journal -guided`**。
- **`/project-sync`**——安全快轉同步加上專案結構掃描。

```mermaid
flowchart LR
    subgraph A["機器 A · Session A"]
        W1["工作中"] --> AFK["<b>/afk</b>（純唯讀）<br/>或 <b>/closeout</b>（full / -mini）"]
        W1 --> HO["<b>/handoff</b><br/>榨出揮發記憶"]
    end

    AFK -->|"你自己推（或核准保存）"| DISK[("git · 計劃書<br/>日記 · 交棒帖")]
    HO -->|"寫出交棒帖"| DISK
    HO -.->|"貼給別的工具"| OTHER["另一個模型<br/>或全新 session"]

    DISK --> YT["<b>/yourturn</b><br/>同步與分流"]

    subgraph B["機器 B · Session B"]
        YT --> W2["工作中"]
    end

    W2 -.->|"再繞回來"| AFK
```

---

## 實際印出來長這樣

在一個 demo repo 實跑 `/afk` 的輸出——裡面有一筆沒 push 的 commit，還有一個沒收乾淨的暫存檔：

![/afk 的終端機輸出：未 push 的 commit 排第一個、未追蹤的草稿檔、服務檢查，以及 api/retry.py 跟第一份該讀的文件之間的漂移](docs/media/afk-zh-TW.svg)

---

### 離機和重接實測

下面兩張圖整理自兩個獨立測試庫的命令輸出。第一個庫裡，報告已經 commit、還沒 push，草稿則還沒加入 Git。

![離機檢查顯示一筆未推送的提交、修改過的筆記和未追蹤的草稿](docs/media/departure.png)

第二個庫第一次 pull 成功，接力卻在確認前中斷。再跑一次，兩筆提交各出現一次，最後才記下新的接力起點。

![接力中斷前後都能看到同樣兩筆提交](docs/media/pickup.png)

## 快速開始

### 方式一：Claude Code Plugin（Claude Code 使用者推薦）

在互動式 Claude Code session 裡執行：

```
/plugin marketplace add unomae/relay-kit
/plugin install relay-kit@relay-kit
```

如果想用 CLI 只裝在單一 repo，切到該 repo 根目錄執行：

```bash
claude plugin marketplace add unomae/relay-kit --scope local
claude plugin install 'relay-kit@relay-kit' --scope local
claude plugin list
```

確認列表裡 `relay-kit@relay-kit` 顯示 `Scope: local` 且 `Status: enabled`。`marketplace add` 只註冊來源，仍需跑 `install`。

### 方式二：Codex、Antigravity、Cursor、Orca 或其他支援 `SKILL.md` 的工具

[`plugins/relay-kit/skills/`](plugins/relay-kit/skills/) 裡的 6 個目錄都是標準 `SKILL.md` 加可攜 Bash 片段，沒有額外執行期依賴。把這個 repo clone 下來，複製或 symlink 到工具的 skills 資料夾（例如 `~/.agents/skills/` 或 `<repo>/.agents/skills/`）就能用：

```bash
git clone https://github.com/unomae/relay-kit.git ~/relay-kit
mkdir -p ~/.agents/skills
for s in afk closeout handoff yourturn journal project-sync; do
  ln -s ~/relay-kit/plugins/relay-kit/skills/"$s" ~/.agents/skills/"$s"
done
```

非 Claude Code 工具沒有外掛的 `userConfig` 設定介面，需要自訂 `workspace_root`、`vault_root`、`journal_dir`、`handoff_dir` 時，直接寫在 repo 內 `.claude/relay.config.md` 的 **Notes** 區即可。

### 補上 repo 設定檔

把設定範本複製進你的 repo，再改成自己的表：

```bash
mkdir -p .claude
curl -o .claude/relay.config.md https://raw.githubusercontent.com/unomae/relay-kit/main/templates/relay.config.md
```

或照 [`templates/relay.config.md`](templates/relay.config.md) 手動建立 `.claude/relay.config.md`。

Skill 是在 session 啟動時載入的，裝完要開一個新 session 才叫得動，接著試跑：

```
/relay-kit:afk
```

（在 Codex、Antigravity 或 Orca 可直接說 `$afk` 或 `afk`。）

**完全不設定也能跑**，只是拿到的會是 Git 層的檢查，少了專案層判斷。設定檔讓儀式說得出這類提醒：*「你改了 api 的 retry 邏輯，但它的計劃書從那之後沒動過。」*

### 更新

裝好的 Claude Code plugin 不會自己升級。先更新 marketplace，再更新 plugin：

```bash
claude plugin marketplace update relay-kit
claude plugin update relay-kit@relay-kit
```

用 `--scope local` 裝的話，兩條都要在該 repo 根目錄執行，第二條加上 `--scope local`。用 symlink 掛進 `.agents/skills/` 的話，執行 `git -C ~/relay-kit pull --ff-only` 就能同步更新。

更新完重開新 session。`.claude/relay.config.md` 不會被覆蓋。版本異動見 [`CHANGELOG.md`](CHANGELOG.md)。

---

## 設定檔

每個 repo 一份 `.claude/relay.config.md`，裡面三張表加一段 **Notes**。刻意用 Markdown 而不是 JSON／YAML，是因為 **agent 讀它的方式跟你一樣**，沒有 parser；寫壞一行頂多退化成「這欄沒設定」，不會整份報錯讓儀式停擺。

**Projects**——新來的人從哪份文件讀起？哪行指令能證明專案還活著？

| Project | First read | Verify command | Success evidence | Warnings |
| :-- | :-- | :-- | :-- | :-- |
| `api` | `api/README.md` | `pytest -q` | exit 0、`0 failed`、無 skip | migration 會打到共用 staging |

`Success evidence` 是最常被跳過、事後也最容易後悔的一欄。少了它，*「我跑過測試了」*沒有人能驗——包括下一個 agent。

**Services**——port 和啟動指令。`/afk` 用來提醒你服務還開著，`/yourturn` 告訴下一台電腦該啟什麼。

**Adapters**——選配檢查，預設全關，下面有完整清單。

跟著機器走的值（工作區根目錄、repo 外的筆記庫、找不到 repo 時的 fallback 路徑、`/handoff` 輸出位置）在 Claude Code 透過 `/plugin` → Relay Kit → configure 設定，其他工具寫在 **Notes**。

---

## 安全邊界

**在 `/afk`、`/handoff`、`/yourturn`（預設純唯讀）：**

- 絕不 `commit`、`push`、`stash`、`reset`，也不改動工作區檔案
- 絕不代解 conflict
- 絕不關掉正在跑的服務，也不刪檔
- 絕不覆蓋還沒 commit 的改動

**在 `/closeout`（明確授權下的收工流程）：**

- 預設在階段 B 等你一次確認才寫入；只有當次明說授權，或在設定檔 Notes 開啟 `closeout_auto_git: yes`，階段 A 才會自動 commit 與快轉 push
- 永遠禁止 `--force` push、`reset --hard`、`clean -f`、自動 merge、自動 stash 或關服務
- 絕不整庫盲加（`git add -A`），commit 前一律單獨讀回 `git diff --cached --name-only`
- 絕不刪除未合併分支、本機分支，也不覆寫其他 session 寫進日記的原文

巡檢會分開標明已檢、未檢、失敗和不適用。Git 同步失敗時接力會立刻停手。本機檢查無異常，不代表檔案已經同步到另一台電腦。

### 接力中斷後，哪些東西還找得回來？

- **離機巡檢**：`/afk` 會標出暫存區還沒歸檔的草稿與報告，以及缺少計劃書或日記指標的跨機待驗項，但不會替你搬檔或改檔。
- **收工存檔**：`/closeout -mini` 只收當前 session 範圍、不干擾並行 session；`/closeout` full 會跑完兩階段收尾並回讀遠端 SHA。
- **交棒**：`/handoff` 把來源版本和必要附件寫進去敏的 Markdown 交棒帖。到另一台電腦後交給 `/yourturn` 核對附件是否存在。已 commit 的檔案也可能還沒 push。
- **接手**：`/yourturn` 在快轉 pull 之前，把起點記在 `$XDG_CACHE_HOME/relay-kit/`（預設 `~/.cache/relay-kit/`）。中斷後在同一工作樹、同一條分支重跑，就能找回上次拉下來的提交。摘要備妥才會更新起點。快取被清掉會失去這段紀錄；快取鎖住或讀不到會直接停手，清殘留鎖前先確認沒有其他行程在寫。
- **寫日記**：`/journal` 會在確認後重讀當日檔案，遇衝突就停下問人。如果編輯工具無法在寫入當下檢查版本，最後一刻仍有競態風險，不會宣稱原子合併。

---

## 每個檢查為什麼存在

每一條都來自實際踩過的坑：

| 檢查 | 來自哪次事故 |
| :-- | :-- |
| 「已 commit 未 push」排在最前面 | 到了另一台電腦 pull 下來什麼都沒有，東西前一晚就 commit 了，只是沒 push。 |
| 平行多庫與 nested repo 掃描 | 工作區裡有多個平行 repo 或嵌套 repo，主庫 `git status` 一片乾淨，旁邊那庫卻留了一整天沒推的改動。 |
| 未追蹤／被 `.gitignore` 忽略的 `PLAN.md` 偵測 | 更新完計劃書卻因命中忽略規則沒進 Git，另一台電腦拉下來完全沒看到。 |
| Worktree 與已併入遠端分支盤點 | 多代理並行開發留下大量已併入的 worktree 與遠端殘留分支，把每次巡檢輸出淹沒。 |
| 偵測被壓平的 symlink | Windows checkout 把版控 symlink 寫成普通文字檔，沒人警告，下一次 commit 就幫所有人弄壞它。 |
| 「這次 pull 改到了 relay 自己」 | 指令在 pull **之前**載入，pull 更新了自己時你跑的還是舊版，輸出看起來完全正常但其實不準。 |
| 程式和計劃書的漂移 | 計劃書說一套、程式說另一套，下一個 session 卻相信了計劃書。 |
| 佇列卡死排在待審 PR 前面 | 做完沒銷帳的項目卡在佇列頭，fail-closed 排程器於是每晚靜默跳過。 |
| 「查詢失敗」要大聲講，不准印成「沒有東西」 | macOS 預設沒有 `timeout`，錯誤被重導吃掉後印成「一切正常」，那個檢查其實死了好幾天。 |

最後一條是整套工具的地基：**真正危險的輸出從來不是錯誤訊息，而是一支根本沒跑過的檢查，交出來的一張乾淨報告。**

---

## Adapters（選配檢查）

預設全關，避免裝完就出現一整螢幕在你的環境裡永遠不會觸發的項目。需要哪個就在設定檔的 Adapters 表改成 `yes`。

| Adapter | 加了什麼 |
| :-- | :-- |
| `nested-repos` | 掃描主 repo 裡面嵌套的其他 git checkout |
| `multi-repo-sweep` | 掃描 `workspace_root` 下的平行 repo 與所有已登記 worktree（`/afk` 離線快照，`/yourturn` 安全 `--ff-only` 對帳） |
| `worktree-hygiene` | 盤點可安全移除的已併入 worktree、未併入本機分支、stash 與 `origin` 上已併入的殘留遠端分支 |
| `plan-hygiene` | 偵測未追蹤或被 `.gitignore` 忽略的 `PLAN.md`，並比對近期 `Plan:` 提交與未勾選計劃項 |
| `symlink-repair` | 偵測被 Windows checkout 壓平的 symlink，並提議還原 |
| `hooks-path` | 確認版控裡的共用 git hook 在這台機器確實有生效 |
| `mirror-skills` | pull 完後同步更新第二個 agent 工具的 skills 鏡像（例如 `.agents/skills/`） |
| `queue-check` | 回報排程自動化佇列卡死、待審 PR 與多階段排程切換進度 |
| `vault-journal` | 日記放在 repo 外面（Obsidian、雲端同步資料夾等） |

各自說明在 [`plugins/relay-kit/adapters/`](plugins/relay-kit/adapters/)。

---

## 相容工具

- **Claude Code**——以 plugin 安裝，指令帶命名空間：`/relay-kit:afk`、`/relay-kit:closeout` 等。
- **Codex、Antigravity、Cursor、Orca**——直接透過 `.agents/skills/` 載入 `plugins/relay-kit/skills/*`（標準 `SKILL.md`，零依賴）。
- **其他 agent 工具**——`/handoff` 會產出已去敏的自帶內容版本，貼到別的模型或全新對話就能接手，不需要存取 repo。
- **人類同事**——交棒帖就是純 Markdown，寫給完全沒參與這次對話的讀者看。

---

## 這些情況不適合

- 你只用一台電腦、一個工具，而且不太會開新 session 接續工作，這套儀式只會增加負擔。
- 你想要工具自動 force-push、自動解衝突或幫你重寫歷史。即使 `/closeout` 也只做快轉保存與明確核准後的動作。
- 你需要完整的專案管理系統。這是交接協定，不是看板工具——它指向你的計劃書，不打算取代它。

---

## 想貢獻

最有價值的貢獻是一個新的 adapter：解決你那種工作環境獨有、但多數人用不到的失效模式。寫法見 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 出處

從一套實際運作的雙機、多工具環境抽離並通用化。`/journal -guided` 的 7 題反思架構改編自 Raymond Hou 的每日日記 skill。

MIT 授權，見 [LICENSE](LICENSE)。
