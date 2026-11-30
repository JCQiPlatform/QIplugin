# Qi Apps for Claude

**Build secure business apps**

Build secure business apps that share users and data - no coding required.

Describe what your team needs in plain English. QI helps you plan, build, test and
publish business apps from Claude, with secure sign-in, centrally managed users,
teams and permissions, and shared data across your apps.

## Available plugins

- [qi-apps](./plugins/qi/README.md) — `./plugins/qi`

Each plugin includes QI's remote MCP connection, development and requirements-review
skills, reference guides, and brand assets. You need a QI account with access to the
tenant you want to use. Complete QI's OAuth sign-in when prompted.

## Install

Clone this repository, then run from its root:

```bash
claude plugin marketplace add .
claude plugin install qi-apps@qi-environments
```

Choose the plugin for the environment you want; you do not need to install every
listed plugin. Once this repository is hosted on GitHub, you can replace `.` in
the marketplace command with its `OWNER/REPOSITORY` name, without cloning first.

## Validate or try locally

Use a current Claude Code release (v2.1.281 or later for directory listing fields).
From this repository's root:

```bash
claude plugin validate . --strict
claude plugin validate ./plugins/qi --strict
```

To try a plugin without installing the marketplace, run `claude --plugin-dir`
followed by its folder from the list above. See each plugin's README for example
prompts, authentication, and how QI works.

## Links and license

- [QI website](https://qi.dev/)
- [Support](https://cutlerit.co.uk/)
- [Privacy policy](https://qi.dev/privacy)
- [Terms of service](https://qi.dev/terms)

This plugin's skills and assets are proprietary. Use is subject to the QI terms of service.
