---
name: catalog
description: Catalog PDFs in a Literature folder, extracting metadata and generating summaries
arguments:
  - name: folder
    description: Path to the Literature topic folder (e.g., Literature/Philosophy)
    required: false
---

# /catalog Command

Catalogs all PDFs in a Literature topic folder by extracting metadata, generating summaries, and updating the folder's README.

## Usage

```
/catalog [folder_path]
```

If no folder is provided, will prompt for the target folder.

## Examples

```
/catalog Literature/Philosophy
/catalog ~/Documents/Library/40-Resources/Literature/AI-ML
/catalog  # Will prompt for folder
```

## What It Does

1. **Scans folder** for PDF files
2. **For each PDF**:
   - Reads first pages to extract metadata
   - Identifies: Authors, Year, Title, Source, DOI
   - Generates 1-paragraph summary
   - Suggests proper filename
3. **Creates/Updates README.md** with all paper entries
4. **Reports results** with suggested renames

## Output

- Updated `README.md` in the target folder
- List of suggested file renames
- Summary count of processed papers

## Naming Convention Applied

```
AuthorLastName_Year__ShortTitle.pdf

Examples:
- Kahneman_2011__Thinking-Fast-and-Slow.pdf
- Ries-Trout_2001__Positioning.pdf
- Johnson-etal_2020__ML-Basics.pdf
```
