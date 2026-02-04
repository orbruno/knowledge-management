---
name: organize
description: Determine where content belongs in the knowledge system
arguments:
  - name: content
    description: File path or description of content to organize
    required: false
---

# /organize Command

Helps determine where content belongs in Orlando's knowledge system based on knowledge organization principles.

## Usage

```
/organize [file_or_description]
```

If no content is provided, will prompt for what needs to be organized.

## Examples

```
/organize ~/Downloads/machine-learning-paper.pdf
/organize "notes from Python course"
/organize "new client project files"
/organize  # Will prompt for content
```

## What It Does

1. **Analyzes content** type and purpose
2. **Applies decision framework**:
   - Is it domain-specific? → Areas/
   - Is it reusable knowledge? → Library/
   - Is it actionable? → GTD/
   - Is it active learning? → Learning/
3. **Recommends location** with full path
4. **Suggests filename** if applicable
5. **Offers to move/copy** the content

## Decision Framework

```
Areas/           → Life domains (self-contained projects)
├── Academic/
├── Professional/
├── Entrepreneurship/
├── Software-Dev/
├── Music/
├── Personal/
├── Finance/
└── Legal/

Library/         → Cross-domain knowledge
├── 10-Reference/  → "What is X?"
├── 20-Guides/     → "How to X?"
├── 30-System/     → Infrastructure
└── 40-Resources/  → External materials

Learning/        → Active skill acquisition
GTD/             → Actions and tasks
Contacts/        → People & organizations
Household/       → Domestic
```

## Output

- Recommended location with reasoning
- Suggested filename (if applicable)
- Option to execute the move
