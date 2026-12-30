# handy-split-lite

Tiny id library for CLI tools.

## Why

Most tools in this space are large and pull in a lot of dependencies. This one does the common case and nothing else.

## Features

- Well documented and tested
- Handles spaces in file names
- Streams large inputs instead of loading them into memory
- Tiny footprint (under 200 lines)
- Optional JSON output for scripting
- Colored output when the terminal supports it

## Getting started

```bash
cargo install free-box-py
```

## Usage

```rust
$ free-box-py ./src
$ free-box-py ./src --json
```

## Roadmap

- Improve error messages for common mistakes
- Consider a config file option
- Add more examples to the README

## License

MIT
