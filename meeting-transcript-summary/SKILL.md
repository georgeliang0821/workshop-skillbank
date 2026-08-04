---
name: "meeting-transcript-summary"
description: "Use this skill when a request asks to turn a meeting transcript into a fixed-format meeting record with sections for Meeting Summary, Decisions, Risks, and Action Items. It applies to meeting-record requests based on caller-provided meeting transcript content and meeting date, matching intents such as 整理會議記錄, 會議摘要, meeting summary, or transcript summary. Do not use it for general document summarization, free-form note taking, or requests to decompose project scope, transcripts, or task lists into a MECE WBS Excel output."
user-invocable: true
disable-model-invocation: false
metadata:
  author: "OpenAI"
  version: "1.0"
  tags:
    - "meeting"
    - "transcript"
    - "summary"
    - "action-items"
  uses_obo: false
---

## Overview
Convert a meeting transcript and meeting date into a fixed four-section meeting summary with structured decisions, risks, and action items.

## When NOT to Use This Skill
If the request is to decompose project scope, a transcript, or a task list into a MECE WBS and output a single-sheet Excel file -> use `wbs-excel-generator`.

## Required Inputs
- `meeting_transcript` — Full meeting transcript text to analyze. Required: yes.
- `meeting_date` — The date of the meeting. Required: yes.
- `attendees` — Optional attendee list to incorporate if provided. Required: no.

Ground Rule: Ask the user for any missing required input before calling external systems.

## API Reference / Sample Code
```python
from __future__ import annotations

meeting_transcript = runtime.get("meeting_transcript")
meeting_date = runtime.get("meeting_date")
attendees = runtime.get("attendees")

missing = []
if not meeting_transcript:
    missing.append("MEETING_TRANSCRIPT")
if not meeting_date:
    missing.append("MEETING_DATE")

if missing:
    print(f"[NEEDS_INFO] missing={','.join(missing)}")
    print("Please provide the missing required meeting inputs so I can generate the fixed-format meeting summary.")
    raise SystemExit(0)

prompt = f"""
You are generating a meeting record from a transcript.

Meeting date: {meeting_date}
Attendees: {attendees if attendees else '未提供'}

Requirements:
1. Output exactly these four sections in Markdown:
   - ## Meeting Summary
   - ## Decisions
   - ## Risks
   - ## Action Items
2. Meeting Summary must be 3-4 sentences.
3. If a section has no content, write '無' explicitly under that section.
4. Action Items must be a Markdown table with columns:
   Owner | Action | Due Date | Priority
5. Due Date should be YYYY-MM-DD when known, otherwise use 未訂.
6. Priority should be High, Medium, or Low.
7. Base everything only on the transcript content.

Transcript:
{meeting_transcript}
"""

result = llm.complete(prompt)
print(result)
```