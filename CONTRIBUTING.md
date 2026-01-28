# Contributing to Documentation Indexes

Thank you for your interest in contributing! This guide will help you add new documentation indexes to the repository.

## Quick Start

1. Fork this repository
2. Create a new branch: `git checkout -b add-<doc-name>`
3. Add your new index (see below)
4. Submit a pull request

## Adding a New Index

### 1. Create the Index Directory

```bash
mkdir indexes/<your-index-name>
cd indexes/<your-index-name>
```

### 2. Generate the Index

Use doc_transformer to index the documentation:

```bash
doc_transformer index <source-url> --output <your-index-name>
```

Example:
```bash
doc_transformer index https://docs.python.org/3/ --output python-docs
```

### 3. Add Metadata

Create a `README.md` in your index directory with the following format:

```markdown
# Python Official Docs

## Metadata

- **Source URL**: https://docs.python.org/3/
- **Version**: 3.12
- **Indexed Date**: 2026-01-11
- **Doc Transformer Version**: 0.5.0
- **Total Docs**: 350
- **Total Chunks**: 2847

## Description

Official Python 3 documentation including language reference, library reference, and tutorials.

## Usage

```bash
# Search the index
doc_transformer search --index-dir python-docs "list comprehension"

# Use with LLM
cat python-docs/llms.txt | llm "How do I use decorators in Python?"
```

## Notes

- Index includes all sections from docs.python.org/3/
- Generated using doc_transformer with default settings
- Last indexed: <date>
```

### 4. Validate the Index

Ensure your index contains all required files:

```
<your-index-name>/
├── INDEX.json        # ✓ Required - Search index
├── GRAPH.json        # ✓ Required - Knowledge graph
├── COMPASS.md        # ✓ Required - Navigation overview
├── llms.txt          # ✓ Required - LLM-optimized text
└── README.md         # ✓ Required - Metadata
```

### 5. Update Main README

Add your index to the table in the main `README.md`:

```markdown
| Index | Source | Docs | Chunks | Last Updated |
|-------|--------|------|--------|--------------|
| python-docs | https://docs.python.org/3/ | 350 | 2847 | 2026-01-11 |
```

## Guidelines

### Source Selection

- **Official documentation** preferred over third-party tutorials
- **High-quality** documentation with clear structure
- **Stable URLs** that don't change frequently
- **Permissive license** (public domain, MIT, Apache 2.0, etc.)

### Index Size

- **Small indexes** (< 10MB): No special handling
- **Medium indexes** (10-100MB): No special handling
- **Large indexes** (> 100MB): Consider using Git LFS or splitting

### Metadata Standards

- Always include version information
- Specify the exact URL indexed
- Include doc_transformer version used
- Add notes about any special handling

## Review Process

Pull requests will be reviewed for:

1. ✅ Completeness (all required files present)
2. ✅ Quality (docs are indexable, no broken links)
3. ✅ Licensing (permissive license, no copyright issues)
4. ✅ Metadata (complete README with all fields)
5. ✅ Validation (INDEX.json and GRAPH.json are valid)

## Re-indexing

When upstream documentation updates:

1. Re-run doc_transformer with the same parameters
2. Update the metadata in README.md (version, date, counts)
3. Submit a PR with the updated index

## Questions?

Open an issue with the `question` label.

## License

All indexes contributed to this repository are licensed under CC0 1.0 Universal (Public Domain).
