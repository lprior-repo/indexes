# Documentation Indexes

Pre-built, version-controlled documentation indexes for AI-powered search. Think of this as "npm for documentation indexes."

## What is this?

This repository contains AI-ready documentation indexes that you can clone and use directly with doc_transformer, without needing to scrape and process documentation yourself.

## Quick Start

```bash
# Clone the repository
git clone https://github.com/lprior-repo/indexes.git
cd indexes

# Use an index directly with doc_transformer
doc_transformer search --index-dir rust-book "ownership in rust"
```

## Available Indexes

| Index | Source | Docs | Chunks | Last Updated |
|-------|--------|------|--------|--------------|
| rust-book | https://doc.rust-lang.org/book/ | Coming Soon | - | - |
| python-docs | https://docs.python.org/3/ | Coming Soon | - | - |
| javascript-docs | https://developer.mozilla.org/en-US/docs/Web/JavaScript | Coming Soon | - | - |
| kubernetes-docs | https://kubernetes.io/docs/ | Coming Soon | - | - |
| typescript-docs | https://www.typescriptlang.org/docs/ | Coming Soon | - | - |

## Index Structure

Each index contains:

```
<index-name>/
├── INDEX.json        # Search index (Tantivy)
├── GRAPH.json        # Knowledge graph with related chunks
├── COMPASS.md        # Navigation overview
├── llms.txt          # LLM-optimized text
├── README.md         # Metadata (source, version, date)
└── chunks/           # Individual chunk files
```

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Adding a New Index

1. Fork this repository
2. Create a new directory for your documentation
3. Use doc_transformer to index the documentation:
   ```bash
   doc_transformer index <source-url> --output indexes/<new-index>
   ```
4. Add a README.md with metadata
5. Submit a pull request

## Using an Index with AI

```bash
# Clone the repository
git clone https://github.com/lprior-repo/indexes.git
cd indexes

# Use with LLMs
cat rust-book/llms.txt | llm "What is ownership in Rust?"

# Or search programmatically
doc_transformer search --index-dir rust-book "borrowing"
```

## License

CC0 1.0 Universal (Public Domain) - Documentation indexes are public domain. See LICENSE for details.
