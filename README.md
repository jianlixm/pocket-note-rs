# pocket-note-rs

Tiny YAML library for batch jobs.

## Why

I kept writing the same helper in every project, so I finally cleaned it up and published it.

## Features

- Tiny footprint (under 200 lines)
- Case-insensitive matching option
- Well documented and tested
- Preserves original file permissions
- Deterministic results
- Configurable via environment variables or flags

## Getting started

```bash
pip install soft-pad-go
```

## Usage

```python
from soft_pad_go import run

run('input.txt')
```

## Roadmap

- Add a Windows-specific test matrix
- Publish prebuilt binaries
- Add shell completions

## License

MIT
