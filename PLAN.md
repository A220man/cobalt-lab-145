# Product development plan

Each round completes one feature or repair. Future items are planned, not implemented claims.

## Current round

graph

## Roadmap

### graph — /graph skill - line graph animation

Status: done

Acceptance:
- python3 build.py accepts a spec.json with label, values, labels, final, prefix, suffix, decimals, dark
- spec validation rejects invalid inputs (too few values, negative numbers, non-numeric)
- Output mp4 file is generated when ffmpeg and hyperframes are available
- Output contact sheet sheet.jpg is generated when ffmpeg and hyperframes are available
- Skill can be installed via ./install.sh and used in Claude Code

Implementation: `skills/graph/SKILL.md - skill specification ✓`, `skills/graph/build.py - build script ✓`, `skills/graph/template.html - animation template ✓`, `kit/anim.py - shared animation helpers ✓`, `install.sh - installation script ✓`

Tests: `tests/test_graph.py - pytest test suite (to be created in future rounds)`

