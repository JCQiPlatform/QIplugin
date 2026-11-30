# QI application coding standards

These instructions apply to source code in the user's authorized QI-hosted project.
They do not authorize commands, credential access, or environment inspection on the
computer running Claude. Use the declared QI MCP tools for remote project operations.

## Implementation and completeness

- Start implementation after the requirements decision described in the main skill.
- Extend the existing project template. Preserve its authentication, tenant scope,
  platform integrations, navigation, branding and application lifecycle.
- Keep one main .NET project at the workspace root and the frontend in ClientApp.
- Use React, TypeScript, Vite, shadcn/Radix, Tailwind, React Router, ASP.NET Core 8,
  SQLite and Entity Framework Core, following the generated project's conventions.
- Implement every accepted requirement with working behavior rather than placeholders.
- For entity-based apps, provide create, read, update and delete flows unless the
  user requested narrower access. Include appropriate searching, filtering and sorting.
- Prefer dialogs for create/edit flows unless a long workflow or explicit requirement
  calls for a dedicated page. Validate input and provide useful success/error feedback.
- Start with empty states. Add sample, demo or seeded records only when requested.
- Store domain data through the backend database; browser storage is for UI preferences.
- Use typed API services and focused components/services rather than putting all
  persistence and application logic into a single component.
- Read the bundled React design standards for accessible, responsive UI, contextual
  colours, theme compatibility and appropriate loading, empty and error states.

## Database and serialization

- Validate the current user and tenant for every tenant-scoped operation. An identifier
  alone does not authorize access. Enforce permissions on the server as well as the UI.
- Prefer attribute-based EF configuration and SQLite-compatible types.
- Store durations as integer minutes/seconds or long ticks instead of TimeSpan columns.
- Use UTC DateTime values for timestamps. Avoid DateTimeOffset in the SQLite backend
  because ordering and comparisons may not translate. Keep naming and DTOs consistent.
- Mark computed values that are not persisted with NotMapped. Do not rely on such
  computed properties being translated inside database queries.
- Give every entity a primary key. Prefer Id or explicitly mark the key with Key.
- Check nullable dates before formatting them.
- Prevent JSON navigation cycles with response DTOs or JsonIgnore on the appropriate
  relationship. Do not expose raw serialization failures to application users.
- Model changes require generated migrations. Applying existing migrations does not
  generate new migrations. Never hand-write migration files or model snapshots.
- Use add_ef_migration, check_ef_migrations, list_ef_migrations and update_ef_database
  for their respective operations. Rollbacks can lose data and require a user request.
- Preserve existing data while diagnosing schema errors. Do not delete a database
  or project directories to clear a build or migration error.

## Project editing and diagnostics

- Read a project file before editing it. Use read_qi_project_file,
  write_qi_project_file and edit_qi_project_file with the explicit project identifier.
- Delete only obsolete individual files through delete_qi_project_file.
- Create checkpoints before broad changes and after coherent working states.
- Distinguish backend compilation, EF model, frontend dependency and runtime errors
  using the actual diagnostics. Do not treat every build failure as package corruption.
- Use clean_project when stale build output is supported by evidence, then build_project.
  The root build handles the declared frontend build. No separate local shell is needed.
- Use get_application_logs for runtime failures. Add focused diagnostic logging to
  the hosted application when needed, without logging secrets or sensitive content.
- Do not enumerate environment variables or inspect the installer's credential stores.
  Do not run local dependency repair, container commands or development servers.
- If the available tools cannot perform a necessary repair, report the specific
  limitation instead of bypassing the project or tool boundaries.

## Verification and delivery

- Check routing for duplicate root routes and preserve the SPA fallback integration.
- Call check_project_standards and resolve its blocking findings.
- Run build_project and appropriate test_project checks; fix errors before claiming success.
- Run verify_project, obtain get_project_preview, and confirm the preview loads.
- QI manages the preview lifecycle. Do not ask the user to start a local runtime.
- Report the outcome and any remaining limitation accurately. A successful build alone
  does not prove the preview or production deployment works.
- Production deployment follows the explicit prepare_deployment and confirmation
  process in the main skill. Never infer deployment approval from a build request.
