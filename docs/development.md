# Maestro development and configuration

Maestro runs on Bun and Hono. HTMX updates the server-rendered views and server-sent events stream agent output. Start in the checkout root with Bun 1.3.14 and the frozen lockfile.

## Commands

```bash
bun run dev --port auto        # start the dev server with file watching
bun run start                  # start the server without file watching
bunx --no-install tsc --noEmit  # type-check using the installed compiler
bun bin/claudesk.mjs --no-open # run the CLI entry without opening a browser
```

The CI workflow runs on branch pushes, pull requests, and merge queue checks. It uses Bun 1.3.14, installs from the frozen lockfile with lifecycle scripts disabled, and runs the TypeScript check above. Dependency review runs separately.

## Manual smoke test

Start the dev server with the command above. Open the configured URL and use a disposable OpenCode session.

- Verify the sidebar lists repositories and existing sessions. Launch a session and submit a prompt.
- Confirm messages stream as the agent runs and that the permission prompt handles both Allow and Deny.
- Switch between two sessions and check that each retains its own messages. Stop a running session, then send a follow-up after a completed run and verify that it resumes.
- Check the browser console and network panel for unexpected errors.

## Configuration and behavior

- Requires Bun and an OpenCode setup with authenticated provider credentials.
- Configuration is stored in `~/.maestro/config.json`; legacy `~/.claudesk/config.json` is read if present.
- Set `CLAUDESK_PORT` or `PORT` to override the default port `3456`.
- Session JSON is persisted under repo-root `.maestro/sessions`; legacy `.claudesk/sessions` files can be imported.
- `repoBlacklistPatterns` in the config can hide repositories from the launch list.
- OpenCode file attachments are not supported yet.
- There is no build step, linter, or test command configured; TypeScript runs directly through Bun.

## Architecture

![maestro architecture diagram](../architecture.png)
