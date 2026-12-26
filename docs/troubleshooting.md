# Connection troubleshooting

Run `npm ci` and `node connection-test.mjs` from the repository root. Configure credentials according to the SDK provider's documentation and `.env.example`.

- Import errors: check the installed Node.js version and run `npm ci` again if dependencies are missing.
- Initialization errors: verify the required environment variables are available to the Node process. Do not print their values.
- Run errors: inspect the SDK error and check network connectivity and authorization.
- Flush errors: distinguish local operation completion from telemetry delivery; the former does not establish the latter.

The script should print its start, completion and flush messages in order. A successful exit is a smoke check, not proof that a remote dashboard has received the event. Verify the named `connection-test` run in an authorized dashboard separately.

When reporting failures, include Node version, SDK version, exit code and sanitized error text. Never include API keys or private telemetry.
