# OpenSpec 慣例

> 自訂 schema 的機制、change 命名。格式規則本身不在這裡。

> 本檔為 `openspec/project.md` 的一部分,導覽見該檔。

---

## 格式規則的正本在 schema,不在這裡

spec / tasks 的格式規範**一律住在**:

```
openspec/schemas/spec-driven-custom/
├── schema.yaml              # 各 artifact 的 instruction(openspec instructions 餵給 AI 的內容)
└── templates/               # 產出檔案的骨架
    ├── proposal.md  ├── spec.md  ├── design.md  └── tasks.md
```

**本檔不重述那些規則。** 能力命名前綴、`api-*` 的請求／回應格式、
**`strategy-*` 的三段驗收**(正確性 / 效能量測項目 / 與前一層的對照)、delta 操作、
塊式切分、design 的寫作要求、驗收條件可證偽、反向驗證、範圍變化的記法——
全部去讀 `schema.yaml`,或直接跑:

```bash
openspec instructions <artifact-id> --change "<name>" --json
```

**為什麼不在這裡也寫一份**:同一條規則放兩個地方,改一處另一處就變成假的。
本檔曾寫「`openspec config` 只支援 global scope,專案預設 schema 進不了版控」——
那是把**指令**的限制誤述成**設定檔**的限制,而 `openspec/config.yaml` 一直都在版控裡。
`schema.yaml` 是被 `openspec instructions` 在產出當下餵給 AI 的那一份,所以它是正本。

**流程與行為規則**(commit 粒度、分支命名、10 步 change 生命週期、
壓測數字必須附測量條件、學習專案的交付要求)的正本在 `CLAUDE.md`,
那份每個 session 都會載入。schema 與本檔都不重述它們。

---

## 自訂 schema 怎麼生效

兩道並存:

| 防線 | 涵蓋 | 失效方式 |
| --- | --- | --- |
| `openspec/config.yaml`(`schema: spec-driven-custom`) | **所有**建立途徑,含在終端機手打 | 被刪或值改錯就**靜默**落回內建 schema |
| `--schema` 旗標 | `.claude/` 底下的 skill 與指令 | 漏帶時顯性可見 |

```bash
openspec new change "<name>" --schema spec-driven-custom
```

> ⚠️ **`openspec config` 指令只支援 global scope,但設定檔是專案層的**——兩者是不同的東西。

---

## change 命名

`<動詞>-<目標>`,kebab-case。動詞用既有的這幾個,不要自創:
`add-`(新增能力)、`fix-`(修錯)、`refactor-`(不改行為的重整)、
`enforce-`(把既有規則變成會失敗的檢查)、`improve-`(既有能力的增強)。

封存後路徑為 `openspec/changes/archive/<YYYY-MM-DD>-<name>/`。

（分支怎麼命名是**另一件事**,見 `CLAUDE.md` 的 Change lifecycle——
分支是交付單位,不跟 change 名綁定。)

---

## 誠實勝過好看

- 做不到的事寫「做不到」與原因,不要寫成待辦
- 驗收沒過就說沒過,附上實際輸出,不要只寫「通過」
- 自己訂的判準後來發現不成立,就更正判準並說明為什麼
- **壓測數字不修飾。** 某層表現不如預期就照實記錄並分析原因 —— 那正是這個專案有價值的部分。
  （量測方法論的完整規則在 `CLAUDE.md` 的 Hard Rules,不在這裡重複。)
