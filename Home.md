# AI Assistant (AIA)

**The Prompt is the Code**

```plain

       ,      ,
       (\____/) AI Assistant (v0.9.11) is Online
        (_oo_)   gpt-4o-mini (supports tools)
         (O)       using ruby_llm (v1.4.0 MCP v0.6.1)
       __||__    \) model db was last refreshed on
     [/______\]  /    2025-07-30
    / \__AI__/ \/      I did not bring any tools
   /    /__\
  (\   /____\

```

Welcome to the **AIA Command-Line Utility**! AIA is a cutting-edge command-line utility that facilitates interaction with AI models through dynamic prompt management. It automates the management of pre-compositional prompts and executes generative AI commands with enhanced features including:

- **Embedded directives** - Dynamic commands starting with `//`
- **Shell integration** - Execute shell commands and use environment variables
- **Embedded Ruby (ERB)** - Full ERB template processing
- **History management** - Track and reuse previous interactions
- **Interactive chat** - Seamless chat sessions with AI models
- **Prompt workflows** - Chain prompts with `--next` and `--pipeline`
- **RubyLLM::Tool support** - Function calling with Ruby tools
- **Shared tools collection** - Ready-to-use tools via shared_tools gem

AIA leverages the [prompt_manager gem](https://github.com/madbomber/prompt_manager) for prompt management, utilizes the [fzf CLI tool](https://github.com/junegunn/fzf) for prompt selection, and includes the [shared_tools gem](https://github.com/madbomber/shared_tools) which provides a collection of ready-to-use functions for use with LLMs that support tools.

---

## Quick Links

- [Installation](installation)
- [Configuration](configuration)
- [Prompt Directives](prompt_directives)
- [Shell Integration](shell_integration)
- [Embedded Ruby (ERB)](embedded_ruby)
- [Executable Prompts](executable_prompts)
- [Development](development)
- [Contributing](contributing)
- [History](history)
- [Roadmap](roadmap)
- [License](license)
- [Dynamic Content](Dynamic-Content)
- [My Most Powerful Prompt](my_most_powerful_prompt)
- [RubyLLM::Tool Support](tools)
- [Piped Content](Piped_Content)
- [Local Model Registry Refresh](local_model_registry_refresh)
- [Examples](Examples)
- [Security Considerations](security)
- [Troubleshooting](troubleshooting)
- [Shell Directive](shell_directive)
- [Ruby Directive](ruby_directive)
- [Terse Option](terse)
- [Switch Options](Switch-Options)
- [Value Options](Value-Options)
- [CLI Options](CLI-Options)
- [Version](version)
- [Fuzzy](fuzzy)
- [Ripgrep](ripgrep)
- [Fzf](fzf)
- [Direnv](direnv)

---

Enjoy exploring and automating your AI workflows with AIA!
