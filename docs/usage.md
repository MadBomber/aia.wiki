## Usage

The usage report is obtained with either `-h` or `--help` options.

```bash
aia --help
```

### Basic Usage Examples

```bash
# Process a prompt file
aia my_prompt

# Use a specific role
aia -r ruby_expert my_prompt

# Start a chat session
aia --chat

# Process a prompt with erb and shell integration
aia my_prompt

# Use a specific output file
aia -o output.md my_prompt
```

### Related Topics
- [What is a Prompt ID?](docs/what_is_a_prompt_id)
- [Configuration](configuration)
- [CLI Options](CLI-Options)
- [Switch Options](Switch-Options)
- [Value Options](Value-Options)
