# Installation

AIA is a Ruby gem that can be installed and run from the command line. Follow these steps to get started:

## Prerequisites
- Ruby (version 2.7 or higher)
- Recommended: [fzf](https://github.com/junegunn/fzf) (for fuzzy prompt selection)

## Install the AIA Gem
```bash
gem install aia
```

## Install CLI Utilities
Some features require additional CLI tools:

```bash
brew install fzf
```

## Setup Prompts Directory
Establish a directory for your prompt text files, parameter history, and usage logs:

```bash
mkdir -p ~/.prompts
```

You can change this location with the `--prompts_dir` option or by setting the `AIA_PROMPTS_DIR` environment variable.

---

For more configuration options, see [configuration.md](configuration.md).
