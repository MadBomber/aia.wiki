# Configuration

AIA offers flexible configuration through command-line options, environment variables, and prompt file directives.

## Configuration Options Table

| Option                | Default Value                  | Environment Variable      |
|-----------------------|-------------------------------|--------------------------|
| out_file              | temp.md                       | AIA_OUT_FILE             |
| log_file              | ~/.prompts/_prompts.log       | AIA_LOG_FILE             |
| prompts_dir           | ~/.prompts                    | AIA_PROMPTS_DIR          |
| roles_prefix          | roles                         | AIA_ROLES_PREFIX         |
| model                 | gpt-4o-mini                   | AIA_MODEL                |
| speech_model          | tts-1                         | AIA_SPEECH_MODEL         |
| transcription_model   | whisper-1                     | AIA_TRANSCRIPTION_MODEL  |
| max_tokens            | 2048                          | AIA_MAX_TOKENS           |
| top_p                 | 1.0                           | AIA_TOP_P                |
| frequency_penalty     | 0.0                           | AIA_FREQUENCY_PENALTY    |
| presence_penalty      | 0.0                           | AIA_PRESENCE_PENALTY     |

## Setting Configuration

You can set options in three ways:

1. **Command-Line Arguments**
   ```bash
   aia --model gpt-4 --max_tokens 4096
   ```
2. **Environment Variables**
   ```bash
   export AIA_MODEL=gpt-4
   export AIA_MAX_TOKENS=4096
   ```
3. **Prompt File Directives**
   Inside your prompt file:
   ```
   //config model = gpt-4
   //config max_tokens = 4096
   ```

## Configuration Flexibility
- Command-line arguments override environment variables.
- Environment variables override prompt file defaults.

For advanced configuration, see [prompt_directives.md](prompt_directives.md) and [shell_integration.md](shell_integration.md).
