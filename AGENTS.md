# IGotThis 工單系統設計規則

- 本 repo 是 Module Design git
- 產品為 IGotThis
- module id 為 `no1_issue_system`
- 工件形式為 React HTML workbench

## 多層配對

- Product git 承載上游決策
- Spec git 仲裁資料與邏輯
- 本 repo 仲裁視覺與互動
- Impl git 跟進設計定案
- 依公司 `company-impact` 核對模組配對，來源為 `~/Doc/ai-company/company_control/data/products/products_registry.md`。

---

## 工件結構

- `project/i-got-this.html`
  - 是瀏覽器入口
- `90_workbench/app.jsx`
  - 承載 router
  - 群組常數是導覽真相
- `10_foundations/`
  - 承載原子 token
- `10_foundations/component_tokens/`
  - 承載元件狀態映射
- `10_foundations/visualizers/`
  - 只讀活 token
- `20_components/`
  - 承載元件與 showcase
- `30_screens/`
  - 承載畫面工件
- `50_explorations/`
  - 承載隔離探索

---

## 命名規則

- remote repo 使用 `i-got-this-design-no1-issue-system`。
- 入口檔使用產品 slug `project/i-got-this.html`。
- Design stage 目錄固定使用兩位數 `NN_lowercase_snake_case`。
- stage 內目錄與檔案使用 `lowercase_snake_case`。
- 有順序的工件使用 `noN_lowercase_snake_case`，序號不補零。
- React export 與瀏覽器全域識別字保留程式碼慣例。
- `AGENTS.md`、`CLAUDE.md` 與 `README.md` 保留平台約定名稱。

---

## 設計仲裁

- token 決議寫入 Foundations
- 元件決議寫入 Components
- 畫面決議寫入 Screens
- Impl 跟隨 export 名稱
- Spec 跟隨視覺狀態
- Explorations 不牽動下游
- Data Model 由 Spec 仲裁
- Logic 由 Spec 仲裁

---

## 設計依據

- [設計基準](project/10_foundations/README.md)說明主題、色階、字體與版面來源。
- [畫面與互動決議](project/30_screens/README.md)涵蓋登入、篩選、日曆選用及工作流程，並說明哪些互動沿用現有元件。
- 篩選條件和流程轉換由工單規格決定。實作狀態查開發 Git，工作追蹤留公司專案管理目錄。

---

## 原生工作規則

- 任何改動先使用 `product-scope`
- Markdown 改動使用 `doc-markdown`
- JSX 不套用 `code-spec`
- 同步範圍依註冊表 sub mapping
- 跨層 branch 名稱必須一致
- 配對 commit 內容必須一致

---

## 相容與漂移控制

- `AGENTS.md` 是本目錄的規則真相
- `CLAUDE.md` 只保留 Claude Code 入口
- 產品規則不得複製回相容入口
- 漂移檢查確認相容入口只含導向規則

## ai-company 共用入口

從獨立 Git 或 worktree 工作時，先核對 `~/Doc/ai-company/AGENTS.md`，再按需要讀取公司方法。

- 產品規劃用 `~/Doc/ai-company/.agents/skills/company-product/SKILL.md`。
- 修改前依 `~/Doc/ai-company/.agents/skills/company-impact/SKILL.md` 核對實際影響。
- 規格工作用 `~/Doc/ai-company/.agents/skills/company-spec/SKILL.md`。
- 跨層唯讀審查用 `~/Doc/ai-company/.agents/skills/company-alignment/SKILL.md`。

公司來源缺失時，繼續本 Git 可獨立完成的通用工作。列明缺口，只暫停依賴公司規則的操作。
