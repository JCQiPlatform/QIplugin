# Qi Apps for Claude

![Qi Apps](assets/logo.png)

**Build secure business apps**

Build secure business apps that share users and data - no coding required.

Build business apps that are ready for your team from day one. Describe what you
need in plain English and QI helps you plan, build, test and publish it from Claude.
Every app starts with a proven design and structure, plus secure sign-in, centrally
managed users, teams and permissions. Your apps can share contacts, organisations,
locations and assets, so they work together without duplicating data.

Use this plugin to create new apps, maintain existing ones, inspect build diagnostics,
and open a working preview in QI's hosted development environment.

## Setup

You need an existing QI account with access to the tenant you want to use. This package
connects to **https://app.qi.dev/mcp** using MCP server **qi**. Complete QI's OAuth
sign-in when Claude requests authentication. The connection is bound to the authorized
tenant; reconnect to change tenants. No credentials are bundled with this plugin.

For local Claude Code testing, run these commands from this plugin's folder
(the folder containing this README, or the root of the extracted plugin ZIP):

```bash
claude plugin validate . --strict
claude --plugin-dir .
```

If you cloned the marketplace repository, run these commands from its root instead:

```bash
claude plugin marketplace add .
claude plugin install qi-apps@qi-environments
```

## Example prompts

- Turn our measurement spreadsheets into an app for any device, with built-in calculations and saved, searchable results.
- Build a facilities app to report issues, assign jobs, log engineers’ time and mileage, and track quality checks.
- Replace paper vehicle checks with a mobile app where drivers submit checks and photos, and managers track defects and repairs.

## How QI works

Review and explicitly approve the full requirements documents before QI creates a new
app, unless you explicitly choose to skip discovery. Production deployment requires
separate confirmation. The plugin uses QI's hosted development environment and
project-specific tools. DataPack tools expose schemas and additive schema changes,
without retrieving business records. Generated apps can use QI's sign-in,
permissions, and shared data services.

## Data and credentials

Claude sends the requirements, project identifiers, source edits, and tool arguments
needed for your request to QI's declared MCP endpoint. QI stores requirements and
project files and returns requested project context, source content, build results,
logs, and preview links. File changes, builds, tests, database migrations and
deployments run in QI's hosted project environment. Build and test operations can
execute the project's code and restore its declared dependencies.

Connect through QI's OAuth sign-in. This plugin does not read credentials or list
environment variables on your computer, and it does not require a local API key.
QI manages hosted application credentials separately from the Claude installation;
keep credential handling inside the application's existing platform integrations.
Do not paste credentials into chat or project files. See the privacy policy for
QI's storage, retention and data-handling terms.

If authentication fails, reconnect QI and check your account's tenant access. For
build or preview failures, ask Claude to inspect the project's build results and
application logs. Contact support if an existing platform integration is missing
or unavailable; do not substitute credentials from your computer.

## Links and license

- [QI website](https://qi.dev/)
- [Support](https://cutlerit.co.uk/)
- [Privacy policy](https://qi.dev/privacy)
- [Terms of service](https://qi.dev/terms)

This plugin's skills and assets are proprietary. Use is subject to the QI terms of service.
