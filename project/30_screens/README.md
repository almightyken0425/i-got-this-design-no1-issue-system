# 工單系統的畫面與互動決議

## 登入與工作流程

- [登入畫面](no7_login_screen/no7_login_screen.jsx)包含登入、註冊兩種狀態。實作逐一對齊名稱與互動。
- [工作流程轉換管理](no8_workflow_transition_screen/no8_workflow_transition_screen.jsx)左欄選擇工單型別，右側分為狀態、轉換與結案原因。可否轉換由工單規格的 `no3_logics/no4_workflow_logic.md` 判定。

## 清單與檢視

- [清單畫面](no1_list_screen/no1_list_screen.jsx)的篩選入口和已套用條件可獨立呈現，無須等待編輯面板。
- 條件編輯沿用 `ColumnConfigPanel` 的互動方式。面板錨定篩選按鈕下方，採絕對定位，點外部收合，不新增浮層元件。
- 開啟時帶入目前已套用的條件。每列有欄位下拉、比對值輸入和移除操作。面板提供「新增條件」、「套用」與「取消」。
- 可用運算子依工單規格 `no1_data_models/no6_view_model.md`。條件組合由 `no3_logics/no7_view_logic.md` 的 `applyViewFilter` 決定。畫面不提供未支援的運算子。
- `AddViewForm` 的日曆選用以既有 `Select` 組裝。日曆選用與篩選面板交由實作組裝，不另設專屬 JSX 工件。
