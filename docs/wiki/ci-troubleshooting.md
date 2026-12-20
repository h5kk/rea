# Troubleshooting CI failures

If **CI required** fails, open the first failed job in the Actions run.
**Portable tests** combines the shard results. The failing shard log names
the individual test file. Jobs that depend on **Static checks** can be
skipped until that check passes.

## Reproduce a failure

Use the Node.js version in `.nvmrc` and the npm version in
`package.json` under `packageManager`. Run `npm ci` from the repository root.

- For **Static checks**, run `npm run check:ci:fast`. If formatting fails,
  run `npx --no-install oxfmt --write` with the reported file paths, inspect
  the diff, then repeat the check.
- For a failed shard, pass the test paths to `npm run test:focused`. It
  prepares the build artifacts used by boundary tests.

```sh
npm run test:focused -- \
  tests/boundary/process/providerVerifierCleanup.test.ts \
  tests/process-global/cutterDescriptorLifetime.test.ts \
  tests/boundary/mcp/javascriptRuntimeObservationMcp.test.ts
```

## Interpret the failure

| Symptom                                                     | What to check                                                                                                                                    |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| A verifier exits with `ERR_MODULE_NOT_FOUND` before cleanup | Compare the verifier's imports with the paths in its temporary fixture. The Frida address stub belongs at `dist/domain/fridaRemoteAddress.js`.   |
| Both descriptor failures report cancellation                | Gate the second close by arrival. Concurrent reads can finish in either order. Only the close still in progress should inherit the abort reason. |
| A second Inspector request fails with `ECONNRESET`          | Check for synchronous schema compilation between loopback requests. Compare both observations first, then validate the retained MCP response.    |

The verifier fixture simulates provider outcomes. For real engine coverage,
follow the [provider verification guide](../testing.md#provider-backed-workflow-verification).
