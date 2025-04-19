## My Most Powerful Prompt

This is just between you and me so don't go blabbing this around to everyone. My most powerful prompt is in a file named `ad_hoc.txt`. It looks like this:

```text
# ~/.prompts/ad_hoc.txt
# Desc: An Ad Hoc prompt for on the fly consultations
# 
# Useful alias as a short-cut:
#   alias chat='aia ad_hoc --terse --chat --shell --erb'
#
# Related documentation:
# - docs/my_most_powerful_prompt.md
# - docs/chat_session_use.md
# - docs/embedded_parameters.md

[WHAT_NOW_HUMAN]

__END__

Everything after the __END__ line is ignored.

This simple prompt is extremely powerful because it allows you to quickly
ask the AI assistant anything without cluttering your shell history with
long prompts. The parameter [WHAT_NOW_HUMAN] will be replaced with whatever
you type when prompted.

For best results, set up the alias in your shell configuration:
alias chat='aia ad_hoc --terse --chat --shell --erb'
```

Yep. Just a single parameter for which I can provide a value of anything that is on my mind at the time. Its advantage is that I do not pollute my shell's command history with lots of text.

```bash
aia ad_hoc
```

I also have a useful alias set up in my shell configuration:

```bash
alias chat='aia ad_hoc --terse --chat --shell --erb'
```

This allows me to simply type `chat` and immediately start a conversation with the AI assistant.

You could also create an executable prompt file like this:

```bash
#!/usr/bin/env aia run
[WHAT_NOW_HUMAN]
```

Where the `run` prompt ID has a `run.txt` file in the prompt directory that is basically empty. Or maybe `run.txt` has some prompt instructions for how to run the prompt - some kind of meta-thinking instructions.

### Related Topics
- [Embedded Parameters](docs/embedded_parameters.md)
- [Chat Session Use](docs/chat_session_use.md)
- [Executable Prompts](executable_prompts.md)
- [My Configuration](docs/my_configuration.md)
- [Terse Option](terse.md)
