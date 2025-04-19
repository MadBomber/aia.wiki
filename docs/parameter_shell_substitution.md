### Parameter and Shell Substitution in Directives

When you combine prompt directives with prompt parameters and shell envar substitutions you can get some powerful compositional prompts.

Here is an example of a pure generic directive.

```bash
//[DIRECTIVE_NAME] [DIRECTIVE_PARAMS]
```

When the prompt runs, you will be asked to provide a value for each of the parameters.  You could answer "shell" for the directive name and "calc 22/7" if you wanted a bad approximation of PI.

Try this prompt file:
```bash
//shell calc [FORMULA]

What does that number mean to you?
```

### Related Topics
- [Embedded Parameters](embedded_parameters.md)
- [Directive Syntax](directive_syntax.md)
- [Shell Integration](../shell.md)
- [Prompt Directives](../prompt_directives.md)
- [Dynamic Content](../Dynamic-Content.md)
