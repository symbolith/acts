---
name: create-justfile
description: Create a justfile for a project, holding only the commands the project runs today under the fixed recipe names run, build, develop, lint, test and clean. Use when the user asks to "create a justfile", "write a justfile", "add a just recipe", "add a recipe", or when a project of any language has no justfile.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# Create Justfile

A recipe exists only for a command the project runs today.
No `default` recipe, no `set`, no attributes, no `@`.

## Names

- Called by `~/.config/nvim/tasks.ini`, never renamed.
    - `run`: start the program
    - `build`: produce the artifacts
    - `develop`: rebuild or serve on every change
    - `lint`: check format and style, change nothing
    - `test`: run the tests
    - `clean`: delete the build output
