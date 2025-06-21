# Executable Prompts

AIA allows you to create prompts that are themselves executable files, enabling powerful CLI-based workflows and pipelines.

## Making a Prompt Executable

See [The "run" Prompt ID](run) for more details.

1. Add a shebang line to your prompt file:
   ```bash
   #!/usr/bin/env aia run --no-out_file
   ```
2. Make the file executable:
   ```bash
   chmod +x my_prompt
   ```
3. Run it like any script:
   ```bash
   ./my_prompt
   ```

## Dynamic Content Processing with --exec

For executable prompt files that contain dynamic content (environment variables, shell commands, ERB templates, or directives), use the `--exec` option in the shebang line:

```bash
#!/usr/bin/env aia run --exec --no-out_file
```

### When to Use --exec

- **With --exec**: Dynamic content is processed (envars, shell integration, ERB, directives)
- **Without --exec**: File is treated as static context content

### Dynamic Content Examples

#### Environment Variable Integration
```bash
#!/usr/bin/env aia run --exec --no-out_file
# File: user_report
# Generate report for current user

Generate a system report for user: [USER]
Current directory: [PWD]
```

#### Shell Command Integration  
```bash
#!/usr/bin/env aia run --exec --no-out_file
# File: log_analyzer
# Analyze recent system logs

//shell find /var/log -name "*.log" -mtime -1
Analyze the log files listed above for error patterns.
```

#### Using Prompt Directives
```bash
#!/usr/bin/env aia run --exec --no-out_file
# File: config_report
# Show current system configuration

//shell hostname
//shell uname -a
//shell df -h
Create a summary report of the system information above.
```

## Example: Top 10 Cities Prompt
```bash
#!/usr/bin/env aia run --no-out_file
# File: top10
# Desc: The top 10 cities by population

what are the top 10 cities by population in the USA. Summarize what people like about living in each city. Include an average cost of living. Include links to the Wikipedia pages. Format your response as a markdown document.
```

## Using Executable Prompts in Pipelines
You can pipe the output to other CLI tools, e.g.:
```bash
./top10 | glow
```

## Prompt Sequences and Pipelines
- Use `--next` for chaining two prompts:
  ```bash
  aia one --next two
  ```
- Use `--pipeline` for chaining multiple prompts:
  ```bash
  aia one --pipeline two,three,four
  ```

## Troubleshooting Executable Prompts

### Common Issue: `__END__` Marker Conflict

**Problem:** When using an executable prompt file that references a base prompt containing a `__END__` marker, the executable file's content may not appear in the LLM input.

**Why This Happens:** In memory, the executable prompt content is appended after the base prompt content. If the base prompt has a `__END__` marker, everything after it (including your executable prompt content) is treated as comments and filtered out.

**Example of the Problem:**

Base prompt file (`~/.prompts/system.txt`):
```text
You are a helpful system assistant.

__END__
Documentation comments here
```

Your executable prompt (`my_script`):
```bash
#!/usr/bin/env aia run system --exec --no-out_file
Check disk usage and report any issues.
```

Result: Only the "You are a helpful system assistant." text gets processed.

**Solutions:**

1. **Replace `__END__` with HTML comments** in your base prompt:
   ```text
   You are a helpful system assistant.
   
   <!--
   Documentation comments here
   -->
   ```

2. **Remove `__END__` entirely** from base prompts used with executable files.

3. **Move comments to the top** of the base prompt file.

### Other Common Issues

**Dynamic Content Not Processing:**
- Ensure you're using `--exec` in your shebang line
- Test with simple environment variables first: `echo "User: [USER]"`

**File Permission Errors:**
```bash
chmod +x my_prompt  # Make file executable
ls -la my_prompt    # Verify permissions
```

**Shebang Line Problems:**
```bash
# Verify AIA location
which aia

# Test shebang syntax
head -1 my_prompt
```

## Best Practices
- Keep your executable prompts in a directory in your `$PATH` or reference them directly by path.
- Use the `--no-out_file` option for STDOUT output to enable piping workflows.
- Use the `--exec` option when your prompt contains dynamic content (envars, shell commands, ERB, directives).
- **Avoid `__END__` markers** in base prompts that will be used with executable prompt files.
- Use HTML comments (`<!-- -->`) instead of `__END__` for documentation.
- Test executable prompts both standalone and in pipeline workflows.
- Debug with `--debug --verbose` flags when troubleshooting.

---

For more on prompt management, see [prompt_management.md](prompt_management).
For advanced chaining, see [prompt_directives.md](prompt_directives).
For detailed troubleshooting, see [troubleshooting.md](troubleshooting).
