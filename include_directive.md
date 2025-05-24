The //include directive is used to include the content of a file into the prompt text of a base file. It is not recursive. Any comments or other directives in the included file are excluded from the inclusion.

`//include path_to_file`

If the `path_to_file` is not absolute, it will be considered relative to the PWD.

You may use normal prompt parameters within the `path_to_file`. For example, `//include [FILE_PATH]` will ask you for the value of `[FILE_PATH]` before the directive is executed.

If the file path does not exist or if the file is not readable, `aia` will abort with an error message explaining that it could not include the designated file.

