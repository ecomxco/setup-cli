# Contributing to Setup CLIs

Thank you for your interest in contributing! This project generates CLI scripts for every connected service in a DTC brand's stack.

## How to Contribute

### Adding a New Service Template

The fastest way to contribute is adding a new service to the built-in registry in `WORKFLOW.md`.

1. **Fork** the repo and create a branch: `git checkout -b add-{service}-cli`
2. **Add the endpoint table** to `WORKFLOW.md` following the existing format:
   - Service name and description
   - Full command table with columns: Command, Type (Read/Write), Endpoint (if applicable), Description
   - Cover 100% of the API surface the service exposes
3. **Add credentials** to `.env.example` with the required environment variables
4. **Update the service count** in README.md and the detection list in Step 1 of the workflow
5. **Submit a PR** with a clear description of the service and its API surface

### Improving CLI Templates

If you want to improve the generated CLI code quality:

- All generated CLIs follow the pattern in `WORKFLOW.md` → Section 4
- The shared utility module lives in `scripts/lib/`
- Improvements to error handling, pagination, rate limiting, or output formatting benefit every generated CLI

### Reporting Issues

- **Bug reports:** Use the [bug report template](.github/ISSUE_TEMPLATE/bug_report.md)
- **Feature requests:** Use the [feature request template](.github/ISSUE_TEMPLATE/feature_request.md)
- **Service requests:** Open an issue titled `[Service] {ServiceName}` with a link to the API docs

## Code Style

- Generated CLIs use ESM (`import`) syntax
- All scripts include `#!/usr/bin/env node` shebang
- Error messages should be human-readable with actionable next steps
- All write operations must support `--dry-run`

## Testing

After modifying the workflow:

- Run `/setup-cli --verify` to test all generated CLIs
- Ensure each new service template includes at least one smoke test command

## Questions?

- 💬 [Book a call](https://ecom-x.com/call)
- 🐛 [GitHub Issues](https://github.com/ecomxco/setup-cli/issues)
