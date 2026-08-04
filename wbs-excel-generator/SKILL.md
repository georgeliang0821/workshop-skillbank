---
name: "wbs-excel-generator"
description: "Use this skill when the request is to turn caller-provided project scope text, a transcript, or a task list into a MECE work breakdown structure and output a single-sheet Excel WBS file. It fits intents such as 生成WBS, 工作分解結構, Excel WBS, work breakdown structure, or WBS export based only on text supplied in the current request. Do not use it for fixed-format meeting records with Meeting Summary, Decisions, Risks, and Action Items; those should go to the meeting transcript summary skill instead."
user-invocable: true
disable-model-invocation: false
metadata:
  author: "OpenAI"
  version: "0.1.1"
  tags:
    - "wbs"
    - "excel"
    - "project-planning"
    - "work-breakdown"
  uses_obo: false
---

## Overview
Decompose caller-provided project scope text, transcripts, or task lists into a MECE WBS and generate a single-sheet Excel (.xlsx) output.

## When NOT to Use This Skill
If the request is to turn a meeting transcript into a fixed-format record with Meeting Summary, Decisions, Risks, and Action Items -> use `meeting-transcript-summary`.

## Required Inputs
- `project_text` — Provide the project scope description, transcript, or task list to decompose into a WBS. Required: yes.
- `breakdown_depth` — Provide the desired hierarchy depth for decomposition; if omitted, default to level 2. Required: no.
- `output_filename` — Provide the desired Excel filename; if omitted, use the project name plus the current date. Required: no.

Ground Rule: Ask the user for any missing required input before calling external systems.

## API Reference / Sample Code
```python
from __future__ import annotations

from datetime import date
from io import BytesIO
import re
from openpyxl.utils import get_column_letter

from openpyxl import Workbook
from openpyxl.styles import Alignment, Font

project_text = runtime.get("project_text")
breakdown_depth = runtime.get("breakdown_depth")
output_filename = runtime.get("output_filename")

missing = []
if not project_text:
    missing.append("PROJECT_TEXT")

if missing:
    print(f"[NEEDS_INFO] missing={','.join(missing)}")
    print("Please provide the missing project text so I can build the WBS Excel file.")
    raise SystemExit(0)

try:
    depth = int(breakdown_depth) if breakdown_depth is not None else 2
except (TypeError, ValueError):
    depth = 2

depth = max(1, min(depth, 3))

prompt = f"""
You are creating a Work Breakdown Structure (WBS) from caller-provided text.

Requirements:
1. Read only the provided text.
2. Identify major work packages.
3. Decompose the work using MECE principles to the requested depth.
4. Do not include items explicitly stated as out of scope or excluded.
5. If the text is too brief to determine task boundaries reliably, respond with exactly:
   [NEEDS_INFO] missing=BREAKDOWN_BOUNDARY
   Then on the next line briefly ask how fine-grained the breakdown should be.
6. Return JSON only with this schema:
   {{
     "project_name": "string",
     "rows": [
       {{
         "wbs_id": "1",
         "task_name": "string",
         "owner": "string or empty",
         "status": "string or empty",
         "notes": "string"
       }}
     ]
   }}
7. Task names should be concise.
8. Owners and statuses should be filled only when clearly stated in the source text.

Requested depth: {depth}
Source text:
{project_text}
"""

result = llm.complete(prompt).strip()

if result.startswith("[NEEDS_INFO]"):
    print(result)
    raise SystemExit(0)

wbs = json.loads(result)
project_name = (wbs.get("project_name") or "project").strip() or "project"
rows = wbs.get("rows") or []

def default_filename(name: str) -> str:
    slug = re.sub(r"[^a-zA-Z0-9_-]+", "-", name.strip()).strip("-").lower()
    slug = slug or "project-wbs"
    return f"{slug}-{date.today().isoformat()}.xlsx"

filename = output_filename or default_filename(project_name)
if not filename.lower().endswith(".xlsx"):
    filename = f"{filename}.xlsx"

wb = Workbook()
ws = wb.active
ws.title = "WBS"

headers = ["WBS編號", "任務名稱", "負責人", "狀態", "備註/來源"]
ws.append(headers)

for cell in ws[1]:
    cell.font = Font(bold=True)
    cell.alignment = Alignment(horizontal="center")

for item in rows:
    wbs_id = str(item.get("wbs_id", "")).strip()
    task_name = str(item.get("task_name", "")).strip()
    owner = str(item.get("owner", "")).strip() or "未定"
    status = str(item.get("status", "")).strip() or "未開始"
    notes = str(item.get("notes", "")).strip()

    parts = [p for p in wbs_id.split(".") if p]
    depth_level = max(len(parts) - 1, 0)
    current_row = ws.max_row + 1

    ws.cell(row=current_row, column=1, value=wbs_id)
    name_cell = ws.cell(row=current_row, column=2, value=task_name)
    name_cell.alignment = Alignment(indent=depth_level)
    ws.cell(row=current_row, column=3, value=owner)
    ws.cell(row=current_row, column=4, value=status)
    ws.cell(row=current_row, column=5, value=notes)

    if depth_level > 0:
        ws.row_dimensions[current_row].outlineLevel = depth_level

ws.freeze_panes = "A2"
last_col = get_column_letter(len(headers))
ws.auto_filter.ref = f"A1:{last_col}{ws.max_row}"

for i, _ in enumerate(headers, start=1):
    ws.column_dimensions[get_column_letter(i)].width = 30 if i == 2 else 16

buffer = BytesIO()
wb.save(buffer)
buffer.seek(0)

artifacts.write_binary(filename, buffer.getvalue(), content_type="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet")
print(f"Generated {filename}")
```