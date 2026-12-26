---
name: caption-and-brand-polish
description: Select and apply animated caption templates, brand kits, 9:16 speaker reframing, and safe-zone-verified motion graphics in Levea.
---

# Caption and Brand Polish

Use this skill to configure caption styling, brand identity, and visual polish for Levea video edits.

## Workflow

1. **Discover Caption Styles:** Call `list_caption_templates` to inspect the 200+ built-in templates (such as `hormozi`, `mrbeast`, `viral-pop`, `karaoke`, `neon-pop`, `subtitle-bar`, `spotlight`) and any user-saved templates.
2. **Discover or Update Brand Kits:** Call `list_brand_kits` and `get_brand_kit` to inspect palette colors, typography, logos, and voice settings, or `create_brand_kit` / `update_brand_kit` when the user provides brand guidelines.
3. **Apply:** Call `apply_caption_template` for the chosen template. Find title, B-roll and motion-graphics actions with `search_tools`, then run them with `execute_batch` using the brand kit's colors and fonts.
4. **Verify Safe Zones:** Look at the captions and graphics with `render_preview`, then run `VERIFY_EDIT` through `execute_action` and fix what it reports.
