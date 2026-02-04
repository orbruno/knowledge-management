---
name: catalog-literature
description: |
  Catalog PDFs in a Literature folder by extracting metadata, generating summaries,
  and creating/updating the folder's README. Use when the user wants to catalog,
  index, or document papers in a Literature topic folder.

  Triggers: "catalog papers", "index PDFs", "create literature index", "update README with papers"
---

# Catalog Literature Skill

This skill catalogs PDFs in a Literature topic folder by:
1. Reading each PDF to extract metadata (author, year, title, source, DOI)
2. Generating a 1-paragraph summary for each paper
3. Suggesting proper filenames following the naming convention
4. Creating or updating the folder's README with all entries

## Usage

```
/catalog [folder_path]
```

**Examples**:
- `/catalog Literature/Philosophy`
- `/catalog ~/Documents/Library/40-Resources/Literature/AI-ML`

## Workflow

1. **Identify target folder**: Use provided path or ask user
2. **List PDFs**: Find all `.pdf` files in the folder
3. **Process each PDF**:
   - Read first 3-5 pages
   - Extract metadata
   - Generate summary
   - Determine suggested filename
4. **Compile README**: Create structured README with all entries
5. **Report results**: Show what was cataloged, suggest renames

## Output Format

Creates/updates `README.md` in the target folder with:

```markdown
# [Topic Name] Literature

Papers and resources related to [topic].

## Papers

### Author_Year__Title.pdf

| Field | Value |
|-------|-------|
| **Authors** | Full author list |
| **Year** | YYYY |
| **Title** | Full title |
| **Source** | Journal/Publisher |
| **DOI** | DOI or N/A |

**Summary**: One paragraph summary...

---

[More entries...]

---
Last Updated: YYYY-MM-DD
Total Papers: N
```

## Naming Convention

**Pattern**: `AuthorLastName_Year__ShortTitle.pdf`

- Single author: `Kahneman_2011__Thinking-Fast-and-Slow.pdf`
- Two authors: `Ries-Trout_2001__Positioning.pdf`
- Three+ authors: `Johnson-etal_2020__ML-Basics.pdf`
- With modifiers: `Gamma-etal_1994__Design-Patterns--2nd-Ed.pdf`

## Parallel Processing

For folders with many PDFs, the skill can spawn multiple `literature-cataloger` agents in parallel to speed up processing.
