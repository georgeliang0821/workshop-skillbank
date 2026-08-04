---
name: "calendar-action-followup-planner"
description: "Use this skill when a request asks to plan this week's or next week's follow-up work by matching open action items to calendar availability and proposing concrete time slots. It fits intents such as action item follow-up, follow-up scheduling, 安排跟進, 安排行動項目跟進, calendar follow-up plan, or 有空時段安排 follow-up, using CalendarTools and open action-item records as the source of truth. Do not use it for transcript-to-record requests that should go to `meeting-transcript-summary`, or for MECE WBS Excel generation that should go to `wbs-excel-generator`."
user-invocable: true
disable-model-invocation: false
metadata:
  author: "OpenAI"
  version: "0.2.0"
  tags:
    - "calendar"
    - "action-items"
    - "follow-up"
    - "scheduling"
    - "planning"
  uses_obo: false
---

## Overview
Create a weekly follow-up plan by matching open action items to available calendar slots and labeling each result with its source.

## When NOT to Use This Skill
If the request is to turn meeting transcript content into a fixed-format record with summary, decisions, risks, and action items -> use `meeting-transcript-summary`.
If the request is to turn project scope text, a transcript, or a task list into a MECE Excel WBS artifact -> use `wbs-excel-generator`.

## Required Inputs
- `assumed_freebusy_windows` — User-provided assumed available time windows for this week to use when the Agent 365 Calendar MCP response cannot be used and `data/sample-calendar-week.json` cannot be read. Provide explicit time windows that should be treated as free slots. Required: no, but it can satisfy the fallback requirement when calendar data is unavailable.

Ground Rule: Ask the user for any missing required input before calling external systems.

Needs-Info contract: when the Agent 365 Calendar MCP call fails, `data/sample-calendar-week.json` cannot be read, and the caller did not provide `assumed_freebusy_windows`, print a single line `[NEEDS_INFO] missing=ASSUMED_FREEBUSY_WINDOWS` on one line, print a short human explanation on the next line, then `raise SystemExit(0)`.

## API Reference / Sample Code
Use the agent365-calendartools MCP server as the primary calendar source. For the target week, call the `agent365-calendartools` tool for the user's own schedule and treat its returned availability as the source of truth when that call succeeds.

Parse the MCP response into normalized free-slot records that preserve the slot day, start time, end time, and a `source` label such as `agent365_mcp`. Then read `data/past-action-items.json`, keep only items whose status is `open`, and pair open items with available slots in order to produce concrete follow-up suggestions.

If the CalendarTools MCP call fails or returns no usable free slots, read `data/sample-calendar-week.json` and normalize its `available_slots` entries as the fallback calendar source, labeling them `sample_calendar_file`.

If neither the CalendarTools MCP response nor the bundled sample calendar file can be used, check `assumed_freebusy_windows`. If it is present, treat those user-provided windows as assumed available slots for this week, convert them into explicit slot records labeled `assumption`, and continue scheduling instead of stopping. If it is missing, tell the user exactly that assumed available time windows for this week are required, emit `[NEEDS_INFO] missing=ASSUMED_FREEBUSY_WINDOWS`, and stop.

When producing the final output, include three sections in order:
- available slots, with the time window and its source label
- open items needing follow-up, with owner, action text, due date, and source item id
- suggested scheduling, where each suggestion names the action item and the matched calendar slot

Do not fabricate calendar data, hidden prioritization rules, or runnable MCP client code. For MCP-driven steps, describe the tool call in natural language and name the tool exactly; only the local file-reading and list-matching logic should be implemented as executable code if local code is needed later.