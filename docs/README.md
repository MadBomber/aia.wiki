# AI Assistant (AIA)

**The prompt is the code!**

```plain
     ,      ,                 AIA is a command-line utility that facilitates
     (\____/) AI Assistant    interaction with AI models. It automates the
      (_oo_)   Fancy LLM      management of pre-compositional prompts and
        (O)     is Online     executes generative AI (Gen-AI) commands on those
      __||__    \)            prompts. AIA includes enhanced features such as
    [/______\]  /               * embedded directives * shell integration
   / \__AI__/ \/                * embedded Ruby       * history management
  /    /__\                     * interactive chat    * prompt workflows
 (\   /____\
```

AIA leverages the [prompt_manager gem](https://github.com/madbomber/prompt_manager) to manage prompts. It utilizes the [CLI tool fzf](https://github.com/junegunn/fzf) for prompt selection.

**Most Recent Change**: Refer to the [Changelog](CHANGELOG)

**Notable Recent Changes:**
- **Directive Processing in Chat and Prompts:** You can now use directives in chat sessions and prompt files with the syntax: `//command args`. Supported directives include:
  - `shell`/`sh`: Execute shell commands
  - `ruby`/`rb`: Execute Ruby code
  - `config`/`cfg`: Display or update configuration
  - `include`/`inc`: Include file content
  - `next`: Specify the next prompt ID in a sequence
  - `pipeline`: Specify a pipeline of prompt IDs to process
  - `clear`: Clear the context (handy in a chat session)
  - `help`: Show available directives

## Table of Contents

- [Installation](installation)
- [What is a Prompt ID?](what_is_a_prompt_id)
- [Usage](usage)
- [Configuration Options](configuration)
  - [Configuration Flexibility](configuration_flexibility)
  - [Expandable Configuration](expandable_configuration)
- [Embedded Parameters as Placeholders](embedded_parameters)
- [Shell Integration inside of a Prompt](shell)
    - [Dynamic Shell Commands](dynamic_shell_commands)
    - [Shell Command Safety](shell_command_safety)
    - [Chat Session Use](chat_session_use)
- [Embedded Ruby (ERB)](erb)
- [Prompt Directives](prompt_directives)
  - [Parameter and Shell Substitution in Directives](parameter_shell_substitution)
  - [Directive Syntax](directive_syntax)
  - [AIA Specific Directive Commands](prompt_directives.md#aia-specific-directive-commands)
    - [//config](prompt_directives.md#config)
    - [//include](prompt_directives.md#include)
    - [//ruby](prompt_directives.md#ruby)
    - [//shell](prompt_directives.md#shell)
    - [//next](prompt_directives.md#next)
    - [//pipeline](prompt_directives.md#pipeline)
  - [Using Directives in Chat Sessions](prompt_directives.md#using-directives-in-chat-sessions)
- [Prompt Sequences](prompt_directives.md#prompt-sequences)
  - [--next](prompt_directives.md#--next)
  - [--pipeline](prompt_directives.md#--pipeline)
  - [Best Practices](best_practices)
  - [Example pipeline](example_pipeline)
- [All About ROLES](roles)
- [External CLI Tools Used](fzf)
- [Shell Completion](shell_integration)
- [My Most Powerful Prompt](my_most_powerful_prompt)
- [My Configuration](my_configuration)
- [Executable Prompts](executable_prompts)
- [Development](development)
- [Contributing](contributing)
- [History of Development](history)
- [Roadmap](roadmap)
- [License](license)
