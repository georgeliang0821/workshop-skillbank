# CHANGELOG — wbs-excel-generator

> 版本規則（SemVer，套用在 Skill 上）：
> - **Patch（0.0.x）**：文字措辭調整、description 微調，不影響輸出結構或既有品質規則的判斷邏輯。
> - **Minor（0.x.0）**：新增品質規則、新增輸入欄位、輸出多了新的區塊或欄位——但既有欄位/區塊沒有被改變或移除，舊的使用方式仍然可用。
> - **Major（x.0.0）**：輸出格式的既有結構被改變或欄位被移除，任何依賴這個 Skill 輸出格式的下游（例如 Portal 前端的 parser、下一個 Skill 的輸入）都可能需要跟著調整。

## v0.1.1 — 2026-07-30
### 變更
- Aligned the sample Excel-writing code in `## API Reference / Sample Code` with the provided `openpyxl` pattern.
- Updated the worksheet-writing example to use `get_column_letter`, per-cell writes, default fallback values for owner/status, adjusted outline grouping, and generated the autofilter range from the header count.
### 原因（對應到的真實案例）
- You asked to change the sample script to match your provided `openpyxl` version while keeping routing and the IO contract unchanged.
- This was a body-only refinement of the example implementation, not a change to skill selection behavior or required inputs.

---

## v0.1.0 — 2026-07-30
- 初版建立。
