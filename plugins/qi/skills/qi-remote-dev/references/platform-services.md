# QI hosted application services

This guide concerns applications running inside QI. The Claude plugin authenticates
only through QI OAuth at its declared MCP endpoint. It does not read, collect or
forward credentials from the installer's machine. Do not inspect local environment
variables, credential stores or configuration to obtain a key for QI.

QI provisions credentials for its hosted applications. Preserve the template's
existing server-side integrations and their managed credential handling. Do not
copy keys into source files, expose them to browsers, log them, or return them in
tool output. If a required integration is unavailable, report that limitation and
ask the project's administrator to configure it through QI.

## SharedModule and DataPack

Use shared tenant records for people, organisations, locations and physical assets.
Do not duplicate these concepts as local EF entities. Application-specific workflows,
transactions, relationships, events and history belong in the application's database.
Use tags and custom fields for classification and simple attributes, not transactional history.

Preserve AddSharedDataPackClient and AddDataPackApiControllers in the template.
Use the existing IDataPackClient and typed entity clients for application operations;
the existing integration handles authorization to the project's linked packs. Keep
endpoint authorization and the packaged controllers' identity-header requirements.
Preserve the frontend DataPack routes exposed by those controllers. Handle missing
default packs and permission failures with useful errors. Do not call platform
promotion APIs directly from application code.

The MCP DataPack tools expose linked schemas and permitted additive schema changes,
not business records. Use list_data_packs and get_data_pack_schema for definitions.
Do not request records, sample values or counts through those tools. Additions are
limited to the authorized project's default linked pack; test and deployed schemas
are promoted through QI's deployment workflow.

## Users, teams and tenant identity

Preserve AddQiPlatformUsers and the existing authentication/authorization pipeline.
Use IUserContext for the authenticated request's identity and tenant context,
IUserService for tenant users and ITeamService for teams and membership. Do not
build a parallel user directory or trust caller-supplied tenant/user identities.

Retain PlatformHeaderAuthenticationHandler and the PlatformUser/PlatformAdmin policies.
Trust identity headers only through the existing platform proxy integration.
Filter all tenant-owned rows by the authenticated tenant, including writes and
identifier lookups. A resource identifier alone is never authorization.

## Platform mail and connectors

Use QI's existing project-bound server-side mail integration. Mail requests contain
recipients, a subject, optional plain/HTML content and an optional sender display
name. The sender address is platform-controlled; blank display names use the project
name, and control characters are rejected. Respect tenant entitlement and handle
forbidden responses usefully. Do not add a separate SMTP service or request a local key.
Mail-address registration and message administration remain platform management tasks.

Use the existing IConnectorClient/ConnectorClient registration for granted on-prem
database queries, internal HTTP APIs and allowed file roots. Preserve its managed
authentication. Use parameterized database requests and administrator-granted resource
names. Handle missing permissions, offline connections, timeouts and truncated results.
Never bypass a resource grant with direct network access or separately collected credentials.

## Branding and runtime

Retain the existing theme, navigation, application logo, manifest and branding hooks.
Use project-supplied branding values and CSS variables rather than hard-coded tenant
names, service addresses or production URLs. Check both light and dark themes.

QI manages internal service addresses, routing, deployment configuration and project
authentication. Use existing typed clients and configured application services rather
than recreating credential discovery or allowing a browser request to choose internal
endpoints or the data environment. Development and production use separate application
data and DataPack environments. Use the configured SQLite connection and EF migrations.
Fail safely when configuration is missing without revealing its contents.
