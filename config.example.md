# Knowledge Management Configuration Example

Copy this file to your project's `.claude/knowledge-management.local.md` and customize.

```yaml
---
# Base path for your Documents folder
base_path: ~/Documents

# Primary knowledge locations
paths:
  areas: ${base_path}/Areas
  library: ${base_path}/Library
  learning: ${base_path}/Learning
  gtd: ${base_path}/GTD
  contacts: ${base_path}/Contacts
  household: ${base_path}/Household

# Library subfolders (knowledge types)
library_structure:
  navigation: 00-Navigation    # Entry points, Maps of Content
  reference: 10-Reference      # Declarative knowledge ("What is X?")
  guides: 20-Guides            # Procedural knowledge ("How to X?")
  system: 30-System            # Infrastructure, configs
  resources: 40-Resources      # External materials, literature

# Literature folder (inside resources)
literature_path: ${paths.library}/${library_structure.resources}/Literature

# Literature topic categories
literature_topics:
  - AI-ML
  - Business-Entrepreneurship
  - Cognitive-Science
  - Data-Science
  - HCI
  - Music
  - Neuroscience
  - Philosophy
  - Psychology
  - Research-Methods
  - Storytelling-Copywriting
  - Sustainability

# Areas (life domains) - customize to your areas
areas_categories:
  - name: Academic
    description: Credentials, thesis, papers
  - name: Professional
    description: Career, employment, brand
  - name: Entrepreneurship
    description: Business ventures
  - name: Software-Dev
    description: Development projects, tools
  - name: Music
    description: Music projects, gear
  - name: Personal
    description: Family, relationships
  - name: Finance
    description: Money, investments
  - name: Legal
    description: Contracts, legal documents

# Naming conventions
naming:
  # BEM-inspired pattern for projects/files
  hierarchy_separator: "__"      # parent__child
  modifier_separator: "--"       # item--variant

  # Literature PDF pattern
  literature_pattern: "AuthorLastName_Year__ShortTitle.pdf"

  # Folder naming
  folder_style: kebab-case       # kebab-case or ProperNoun for names

# Knowledge classification rules
classification:
  # What makes something go to Reference vs Guide?
  reference_keywords:
    - "what is"
    - "definition"
    - "concept"
    - "theory"
    - "principles"
  guide_keywords:
    - "how to"
    - "tutorial"
    - "guide"
    - "setup"
    - "configure"
---
```

## Minimal Configuration

For quick setup, only these fields are required:

```yaml
---
base_path: ~/Documents

paths:
  areas: ${base_path}/Areas
  library: ${base_path}/Library

library_structure:
  reference: 10-Reference
  guides: 20-Guides
  resources: 40-Resources

literature_path: ${paths.library}/${library_structure.resources}/Literature
---
```

## Usage

After creating your config file, the plugin will:
- Use YOUR folder structure instead of defaults
- Apply YOUR naming conventions
- Organize content to YOUR locations
