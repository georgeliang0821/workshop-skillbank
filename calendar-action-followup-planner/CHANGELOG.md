# CHANGELOG — calendar-action-followup-planner

> 版本規則（SemVer，套用在 Skill 上）：
> - **Patch（0.0.x）**：文字措辭調整、description 微調，不影響輸出結構或既有品質規則的判斷邏輯。
> - **Minor（0.x.0）**：新增品質規則、新增輸入欄位、輸出多了新的區塊或欄位——但既有欄位/區塊沒有被改變或移除，舊的使用方式仍然可用。
> - **Major（x.0.0）**：輸出格式的既有結構被改變或欄位被移除，任何依賴這個 Skill 輸出格式的下游（例如 Portal 前端的 parser、下一個 Skill 的輸入）都可能需要跟著調整。

## v0.2.0 — 2026-07-30
### 變更
- Updated the `assumed_freebusy_windows` runtime input so it can directly represent assumed available time windows for this week when CalendarTools cannot be used and `data/sample-calendar-week.json` cannot be read.
- Revised the fallback behavior in `## API Reference / Sample Code` so the skill continues scheduling from `assumed_freebusy_windows` instead of stopping when that assumption data is available.
- Kept the `## Required Inputs` and fallback documentation aligned with the new assumption-based continuation path, including the remaining `[NEEDS_INFO] missing=ASSUMED_FREEBUSY_WINDOWS` stop condition when no fallback data exists.
### 原因（對應到的真實案例）
- A real modify request asked for `assumed_freebusy_windows` to mean assumed free slots for this week, not generic free/busy assumptions.
- A real fallback case required the skill to continue planning when CalendarTools could not run and the sample calendar file could not be read, as long as the user supplied assumed available windows.
- The user explicitly requested that the Required Inputs semantics and the API Reference fallback behavior stay in sync for this IO-contract change.

---

## v0.1.1 — 2026-07-30
### 變更
- Replaced fabricated runnable MCP client code in `## API Reference / Sample Code` with spec-compliant natural-language MCP steps for `mcp_CalendarTools_graph_getSchedule`.
- Kept the local fallback flow explicit: sample calendar file first, then `assumed_freebusy_windows`, with the existing `[NEEDS_INFO] missing=ASSUMED_FREEBUSY_WINDOWS` stop condition preserved.
- Clarified that MCP-driven steps must not include fabricated runnable client code and that only local logic may be executable when needed later.
### 原因（對應到的真實案例）
- A real modify request stated that CalendarTools is an MCP server tool, so the previous sample syntax was incorrect for MCP-driven steps.
- The user explicitly asked to correct the API Reference / Sample Code section so it matches the skill spec without changing the skill's routing or IO contract.

---

## v0.1.0 — 2026-07-30
- 初版建立。
