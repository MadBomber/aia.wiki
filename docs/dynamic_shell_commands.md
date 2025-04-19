#### Dynamic Shell Commands

Dynamic content can be inserted into the prompt using the pattern $(shell command) where the output of the shell command will replace the $(...) pattern. It will become part of the context / instructions for the prompt.

Consider the power of tailoring a prompt to your specific operating system:

```plaintext
As a system administration on a $(uname -v) platform what is the best way to [DO_SOMETHING]
```

Or insert content from a file in your home directory:

```plaintext
Given the following constraints $(cat ~/3_laws_of_robotics.txt) determine the best way to instruct my roomba to clean my kids room.
```

### Related Topics
- [Shell Integration](../shell.md)
- [Shell Command Safety](shell_command_safety.md)
- [Chat Session Use](chat_session_use.md)
- [Shell Directive](../shell_directive.md)
- [Dynamic Content](../Dynamic-Content.md)
