---
name: init
description: Initialize knowledge-management configuration for the current project
arguments: []
---

# /km:init Command

Initializes the knowledge-management plugin configuration for your project.

## What It Does

1. **Creates** `.claude/knowledge-management.local.md` in your project
2. **Prompts** for your base Documents path
3. **Detects** existing folder structure (if any)
4. **Generates** personalized configuration

## Usage

```
/km:init
```

## Interactive Setup

The command will ask:

1. **Base path**: Where is your Documents folder?
   - Default: `~/Documents`

2. **Library structure**: Do you use numbered prefixes?
   - Example: `10-Reference`, `20-Guides` vs `Reference`, `Guides`

3. **Areas**: What life domains do you organize by?
   - Default: Academic, Professional, Software-Dev, etc.

4. **Literature topics**: What categories for papers/PDFs?
   - Default: AI-ML, Philosophy, Psychology, etc.

## Output

Creates `.claude/knowledge-management.local.md` with your settings:

```yaml
---
base_path: ~/Documents

paths:
  areas: ${base_path}/Areas
  library: ${base_path}/Library
  # ... your paths

library_structure:
  reference: 10-Reference
  guides: 20-Guides
  # ... your structure

literature_topics:
  - AI-ML
  - Philosophy
  # ... your topics
---
```

## After Initialization

- The plugin will use YOUR folder structure
- Run `/organize` to classify content to YOUR locations
- Run `/catalog` to process PDFs with YOUR conventions

## Re-running Init

Running `/km:init` again will:
- Detect existing config
- Ask if you want to overwrite or update
- Preserve custom settings if updating
