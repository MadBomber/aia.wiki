# Executable Prompts

AIA allows you to create prompts that are themselves executable files, enabling powerful CLI-based workflows and pipelines.

## Making a Prompt Executable

See [The "run" Prompt ID](run.md) for more details.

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

## Best Practices
- Keep your executable prompts in a directory in your `$PATH` or reference them directly by path.
- Use the `--no-out_file` option for STDOUT output.
- Use comments (`#`) for documentation within your prompt files.

---

For more on prompt management, see [prompt_management.md](prompt_management.md).
For advanced chaining, see [prompt_directives.md](prompt_directives.md).
