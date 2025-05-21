# RubyLLM::Tool Support in AIA

## Overview

AIA supports function calling capabilities through the `RubyLLM::Tool` framework, enabling LLMs to execute custom functions during a chat session. Tools allow LLMs to perform actions beyond generating text, such as retrieving real-time information, executing system commands, accessing external APIs, and performing calculations.

For implementation details, refer to the examples found in the [examples/tools](examples/tools) directory, which contains several ready-to-use tool implementations.

## How to Use Tools

AIA provides three CLI options to manage function calling:

### `--tools` Option

This option specifies where to find tool implementations:

```bash
# Load tools from multiple sources for use in a chat sessionß∑
aia --chat --tools /path/to/tools/directory,other/tools/dir,my_tool.rb

# Or use multiple --tools flags
aia --chat --tools my_first_tool.rb --tools /tool_repo/tools
```

Each path can be:

- A Ruby file implementing a `RubyLLM::Tool` subclass
- A directory containing tool implementations (all Ruby files in that directory will be loaded)

Supporting files for tools can be placed in the same directory or subdirectories.

### Filtering the Tool Paths

The `--tools` option must have exact relative or absolute paths to the tool files to be used by AIA for function callbacks. If you are specifying directories, you may need to filter the entire set of tools to either allow some or reject others based upon some indicator in their file name. The following two options allow you to specify multiple sub-strings to match the tool paths against.

#### `--at`, `--allowed_tools` Option

Filters which tools to make available when loading from directories:

```bash
# Only allow tools with 'test' in their filename
--tools my_tools_directory --allowed_tools test
```

This is useful when you have many tools but only want to use specific ones in a session.

#### `--rt`, `--rejected_tools` Option

Excludes specific tools:

```bash
# Exclude tools with '_v1' in their filename
--tools my_tools_directory --rejected_tools _v1
```

This is ideal for excluding older versions or temporarily disabling specific tools.

## Creating Your Own Tools

To create a custom tool:

1. Create a Ruby file that subclasses `RubyLLM::Tool`
2. Define the tool's parameters and functionality
3. Use the `--tools` option to load it in your AIA session

For further details, refer to the [examples in the repository](examples/tools) or the RubyLLM documentation.
