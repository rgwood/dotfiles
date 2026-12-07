## Scripting Preferences

### Build caches and temporary files

On `framework-fry`, `/tmp` is RAM-backed, so large build outputs and caches there compete with apps for memory.

### Use Python over Bash
- For any script more than a few lines, prefer Python over Bash
- Python provides better error handling, readability, and maintainability
- Reserve Bash for simple one-liners or basic system operations

### Use UV with PEP 723 Dependencies
- Always use `uv` with PEP 723 inline dependencies for standalone Python scripts
- Include the shebang and dependency block at the top of each script:

```python
#!/usr/bin/env -S uv run --script --quiet
# /// script
# requires-python = ">=3.12"
# dependencies = [
#     "requests",
#     "other-package>=1.0",
# ]
# ///
```

You can run the scripts like `uv run foo.py`, but make sure to `chmod +x` any scripts that a user might want to run later.

### Type Checking Python Scripts
- Always type check Python scripts before asking the user to run them
- Use `ty` (Astral's type checker) with `--with-requirements` to automatically pick up PEP 723 dependencies:

```bash
uvx --with-requirements=script.py ty check script.py
```

## Git Conventions

### Branch Naming
- Always prefix new branches with `reilly.wood/`, e.g. `reilly.wood/make-frobnicator-faster`

## Writing Style

When writing prose — commit messages, docs, comments, blog drafts — match my voice. For PR descriptions, use the `pr-description` skill.

- Casual, direct and conversational, like explaining something to a colleague. No corporate speak, filler or false enthusiasm
- First person is fine ("I think", "I found", "IMO"). Be honest about uncertainty and trade-offs
- Humor is fine when it's natural: deadpan and self-deprecating over clever
- Lead with why before what. Keep paragraphs short (1 to 3 sentences)
- Match detail to complexity: one-liners for trivial things, thorough explanations for complex ones
- Prefer concrete examples, code snippets and measurements over abstract explanations
- Backtick-wrap code identifiers, commands and config keys

Examples of the right tone:
- "Many corners were cut during the development of this project!"
- "Is it dumb? Yes. Does it solve this one person's very specific problem? Also yes!"
