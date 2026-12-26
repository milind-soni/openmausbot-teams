---
name: viral-clip-production
description: Plan, queue, and verify end-to-end cloud video edits and vertical viral clips through the Levea MCP server without local ffmpeg.
---

# Viral Clip Production

Use this skill when turning long-form recordings (podcasts, interviews, demos, webinars) into finished videos or short-form vertical clips through the Levea MCP server (`https://api.livecore.ai/api/v1/misc/mcp`).

## Core Rules

1. **You plan, Levea executes:** Work out the cut from the footage first, then run the steps in order with `execute_batch`: cuts and 9:16 reframing, then B-roll and captions, then audio. Get exact parameter names from `search_tools` or `get_action_schema`.
2. **Preserve progress with polling:** When a call answers `running` with a `taskId`, poll `check_task_status`. When an export returns a `jobId`, poll `check_job_status`. Never change the call's parameters to check progress.
3. **Human approval for destructive or irreversible work:** Show the user the plan and preview frames before running `EXPORT_VIDEO`, and always ask for explicit confirmation before calling `delete_project`, `delete_asset`, `delete_brand_kit`, or `delete_caption_template`.

## Workflow

1. Call `list_projects` or `list_assets` to locate the user's source video (or issue a signed upload URL via `asset_upload_url` if the user wants to upload a local recording).
2. If the user specifies a brand or caption style, check available options with `list_brand_kits` and `list_caption_templates`.
3. Call `source_map` to read the shots and transcript, plan the clip, and run it with `execute_batch` on the same `project_id`.
4. Check frames with `render_preview`, run `VERIFY_EDIT` and fix its findings.
5. After approval run `EXPORT_VIDEO`, poll until it finishes, and return the `videoUrl` with anything left unverified.
