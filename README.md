# EPUB Deapplefier

> ⚠️ **Experimental** — Not production-ready. Use at your own risk. This is a side project I built to scratch my own itch. Things may break, APIs may change. Feedback welcome though!

A Deno CLI that strips Apple Books cruft from EPUBs and spits out clean, standards-compliant files. Basically: you've got an EPUB that came through Apple Books, it's got `iTunesArtwork` and other proprietary junk — this tool fixes that.

## What it does

- Converts `iTunesArtwork` → standard `cover.jpg`
- Creates an SVG-based cover page
- Updates `content.opf` with proper metadata
- Keeps your existing styles, adds cover CSS
- Sanitizes filenames for weird characters
- Cleans up Apple-specific metadata and temp files

## Requirements

- [Deno](https://deno.land/) 1.x+
- `zip` (command-line)

For development: [EPUB Check](https://github.com/w3c/epubcheck) — needed for the validation test to pass

## Install

```bash
git clone https://github.com/timurmaio/epub-deapplefier.git
cd epub-deapplefier
```

## Usage

**Important:** The tool works on an **extracted EPUB directory**, not a `.epub` file. EPUBs are ZIPs — extract first:

```bash
unzip your-book.epub -d extracted-book/
```

Then run:

```bash
# Using deno task
deno task start "path/to/extracted-book/"

# Or directly
deno run --allow-read --allow-write --allow-run src/main.ts "path/to/extracted-book/"
```

Output: `<author>-<title>.epub` next to the source directory.

## Development

### Project structure

```
epub-deapplefier/
├── src/
│   ├── main.ts
│   ├── constants/
│   │   ├── paths.ts
│   │   └── templates.ts
│   ├── processor/
│   │   ├── base-processor.ts
│   │   ├── cleanup-processor.ts
│   │   ├── content-processor.ts
│   │   ├── cover-processor.ts
│   │   ├── epub-builder.ts
│   │   ├── epub-processor.ts
│   │   └── metadata-processor.ts
│   └── utils/
│       ├── epub-validator.ts
│       └── fs.ts
└── tests/
    ├── processor/
    │   └── epub-processor.test.ts
    └── utils/
        └── fs.test.ts
```

### Commands

```bash
deno task start <path>   # Run the tool
deno task test           # Run tests
deno task fmt            # Format
deno task lint           # Lint
deno task check          # Type check
```

## Contributing

PRs welcome. Fork, branch, run tests, format, push. Standard flow.

## License

MIT — see [LICENSE](LICENSE).

---

*Built with Deno. No npm, no node_modules, no regrets.*
