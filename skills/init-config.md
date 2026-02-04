---
name: init-config
description: |
  Initializes knowledge-management configuration for a project.
  Creates .claude/knowledge-management.local.md with user's folder structure.

  Triggers: /km:init, "set up knowledge management", "configure km plugin"
---

# Initialize Knowledge Management Configuration

This skill creates a personalized configuration file for the knowledge-management plugin.

## Process

### Step 1: Check for Existing Config

```bash
# Check if config already exists
test -f .claude/knowledge-management.local.md && echo "EXISTS" || echo "NEW"
```

If exists, ask user:
- **Overwrite**: Start fresh
- **Update**: Modify existing
- **Cancel**: Keep current

### Step 2: Gather Information

Use AskUserQuestion to collect:

**Question 1: Base Documents Path**
```
Where is your main Documents folder?
- ~/Documents (default)
- Custom path
```

**Question 2: Library Structure Style**
```
How do you organize your knowledge library?
- Numbered prefixes (10-Reference, 20-Guides, etc.)
- Simple names (Reference, Guides, etc.)
- Custom structure
```

**Question 3: Detect Existing Structure**

If base_path exists, scan for common patterns:
```bash
ls -d ~/Documents/*/ 2>/dev/null | head -20
```

Show detected folders and ask which are:
- Areas (life domains)
- Library (knowledge base)
- Other (GTD, Learning, etc.)

### Step 3: Generate Configuration

Create `.claude/knowledge-management.local.md`:

```yaml
---
base_path: [user_input]

paths:
  areas: ${base_path}/Areas
  library: ${base_path}/Library
  learning: ${base_path}/Learning
  gtd: ${base_path}/GTD
  contacts: ${base_path}/Contacts
  household: ${base_path}/Household

library_structure:
  navigation: 00-Navigation
  reference: 10-Reference
  guides: 20-Guides
  system: 30-System
  resources: 40-Resources

literature_path: ${paths.library}/${library_structure.resources}/Literature

literature_topics:
  - AI-ML
  - Business-Entrepreneurship
  - [detected or default topics]

areas_categories:
  - name: [detected areas]
    description: [auto-generated or user input]

naming:
  hierarchy_separator: "__"
  modifier_separator: "--"
  literature_pattern: "AuthorLastName_Year__ShortTitle.pdf"
  folder_style: kebab-case
---

# Knowledge Management Configuration

Generated on: [date]

## Your Structure

[Summary of detected/configured structure]

## Customization

Edit this file to adjust paths, add categories, or change conventions.
See config.example.md in the plugin for all options.
```

### Step 4: Verify

- Confirm file was created
- Show summary of configuration
- Suggest next steps: `/organize` or `/catalog`

## Example Output

```
Configuration created at .claude/knowledge-management.local.md

Your setup:
- Base: ~/Documents
- Areas: Academic, Professional, Software-Dev, Music, Personal, Finance, Legal
- Library: 10-Reference, 20-Guides, 30-System, 40-Resources
- Literature: 12 topic categories

Next steps:
- /organize [file] - Classify content
- /catalog [folder] - Process PDFs
```
