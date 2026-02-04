---
name: organize-content
description: |
  Helps organize content by determining where it belongs in the knowledge system.
  Use when the user asks where to put files, how to organize content, or needs
  help classifying documents.

  REQUIRES: .claude/knowledge-management.local.md configuration file.

  Triggers: "where should I put", "how to organize", "classify this", "which folder"
---

# Organize Content Skill

This skill helps determine where content belongs based on the user's configured knowledge system.

## FIRST: Load Configuration

Read `.claude/knowledge-management.local.md` to get:
- `paths.*`: Folder locations (areas, library, gtd, learning, etc.)
- `library_structure.*`: Library subfolder names
- `areas_categories`: Life domains
- `literature_topics`: PDF topic categories

If config doesn't exist, prompt: "Run `/km:init` to configure your knowledge system first."

## Usage

```
/organize [file_or_description]
```

**Examples**:
- `/organize this PDF about machine learning`
- `/organize new project files for client work`
- `/organize notes from Python course`

## Decision Framework

### Primary Question: What type of content is it?

**Use paths from config:**

```
Is it about a specific life domain?
├── YES → {paths.areas}/[Domain]/
│   └── Match against areas_categories from config
└── NO → Is it reusable knowledge?
    ├── YES → {paths.library}/
    │   ├── "What is X?" (concepts) → {library_structure.reference}/
    │   ├── "How to X?" (procedures) → {library_structure.guides}/
    │   ├── System infrastructure → {library_structure.system}/
    │   └── External material (PDFs, papers) → {library_structure.resources}/
    └── NO → Is it actionable?
        ├── YES → {paths.gtd}/
        └── NO → Is it active learning?
            ├── YES → {paths.learning}/
            └── NO → Probably doesn't need to be saved
```

### Literature Classification

For papers/PDFs, match against `literature_topics` from config.

Place in: `{literature_path}/[matched_topic]/`

### Key Distinctions

**Library vs Area**:
- Library = Cross-domain, reusable, timeless knowledge
- Area = Domain-specific, project files, deliverables

**Reference vs Guide**:
- Reference = "What is X?" (concepts, definitions)
- Guide = "How to X?" (procedures, tutorials)

## Output

Provides:
1. Recommended location with full path (from config)
2. Reasoning for the recommendation
3. Any suggested filename changes (using naming conventions from config)
4. Related locations to consider
