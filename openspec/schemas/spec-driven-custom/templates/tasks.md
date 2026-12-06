> 每一塊（`##` 標題）須能獨立通過驗證鏈：
> `./mvnw compile && ./mvnw spotless:check && ./mvnw test`
> 動到持久化 / 鎖 / 交易邊界再加 `./mvnw verify`（Testcontainers 整合測試）；
> 動到策略實作再加該層的 k6 壓測，並連同測量條件一起記錄。
> 每塊綠燈才進下一塊。（commit 粒度見 CLAUDE.md 的 Change lifecycle。）
>
> <!-- 交代塊與塊的依賴：哪幾塊互相獨立可先做、哪一塊是動 production code 前的安全網不可跳過。
>      例：塊 1～2 為 A 功能，與塊 3～4 獨立，可先做；塊 3 是改寄信前的 characterization test，不可跳過。 -->

<!--
  塊的切法（後端功能模組的預設順序，沒動到的階段直接刪掉）：
    Migration → Domain/Port → Application Service(TDD) → Out Adapter
    → Controller/DTO → Facade 接線 → ArchUnit guardrail → 整合測試 → 壓測 → 驗證 → 收尾

  切塊的唯一標準是「能不能獨立驗證」，不是「概念上像不像一組」。
  有鏈式依賴的必須綁進同一塊——例如砍欄位會同時打到 service 與 seed，
  拆開就會留下一個編譯不過的中間狀態。
-->

## 1. <!-- 塊名稱 -->

- [ ] 1.1 <!-- 任務描述，要能驗證：做完你知道它是綠的 -->
- [ ] 1.2 <!-- ... -->

## 2. <!-- 塊名稱 -->

- [ ] 2.1 <!-- ... -->
- [ ] 2.2 **反向驗證**：<!-- 刻意改壞哪幾處 production code，逐一確認對應測試真的變紅，再改回來並確認 git diff 乾淨。改不紅的是假測試，重寫。
      併發測試：可能因為錯誤的理由永遠是綠的（執行緒根本沒同時啟動），務必驗。
      新增 ArchUnit 規則且當下沒有真實樣本時：規則掃不到東西也會綠，臨時造一個違規類別確認變紅再刪。 -->

## <!-- N -->. 收尾

- [ ] N.1 跑完整驗證鏈，貼出實際輸出（不要只寫「通過」）
- [ ] N.2 更新 `tasks/todo.md` 對應條目；新踩到的坑寫進 `tasks/lessons.md`
- [ ] N.3 <!-- 需要使用者手動執行的動作：跑 migration、改 .env、觀察首次 CI…… -->

<!--
  實作過程中的兩種常見狀況，直接寫在對應項目上，不要另開文件：

  取消的項目 —— 用刪除線 + 粗體結論 + 理由：
    - [x] 2.4 ~~compose 加開發用 postgres~~ —— **不需要**：開發連共用的
          ~/dev-databases，理由見 openspec/project/backend-runtime.md

  中途插入的塊 —— 用 5b 這種編號插在相關塊後面，並在塊標題下用一段話
  交代它為什麼被併進來（在哪一塊收尾時查出、經誰確認）。
-->
