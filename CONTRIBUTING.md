# Contributing

## Adding a Simulator or Tool

Additions should meet all of these criteria:
- **Publicly accessible**: GitHub repo, live web tool, or npm/pip package
- **Actively maintained or archived with value**: not a 404 or abandoned project
- **Relevant to battle simulation**: not general Pokémon tools (use awesome-competitive-pokemon for broader resources)
- **Open source preferred**: closed-source tools may be listed in the web tools section only

Format for table rows:
```markdown
| [Project Name](https://github.com/...) | Language | Gen support | Description |
```

## Reporting Broken Links

Open an Issue titled `Broken link: [project name]`.

## Code Contributions

Scripts in `scripts/` are reference examples. They must:
- Run with Python 3.10+ standard library only
- Include a docstring explaining purpose and usage
- Produce correct output matching Pokémon Showdown's battle engine behavior
