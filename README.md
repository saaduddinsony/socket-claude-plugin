# Socket BaaS for Claude

The Claude plugin for [Socket](https://trysocket.dev), the open-source backend you run on
your own server. It gives Claude a connection to your own Socket project and three skills
for working on it: read the real schema, write migrations, and check row level security.

The plugin itself is the [`plugin/`](plugin/) folder. Its [README](plugin/README.md) says
what you get, how to set it up in each Claude app, and what it sends and where.

## Install in Claude Code

```text
/plugin install socket-baas --marketplace saaduddinsony/socket-claude-plugin
```

## What is in this repository

- `plugin/`: the plugin. Markdown skills, one connector address that you fill in, an icon.
  Nothing in it runs on your computer.
- `.claude-plugin/marketplace.json`: lets Claude Code install the plugin from here.
- `tests/`: the checks of Anthropic's plugin directory that can be made offline.

## Check a change

```text
pytest tests/
claude plugin validate ./plugin --profile directory --strict
claude plugin validate .
```

Questions and bugs: [open an issue here](https://github.com/saaduddinsony/socket-claude-plugin/issues).
Security problems: see [SECURITY.md](SECURITY.md). Socket itself lives at
[saaduddinsony/socket](https://github.com/saaduddinsony/socket).

## License

Apache License 2.0. See [LICENSE](LICENSE).
