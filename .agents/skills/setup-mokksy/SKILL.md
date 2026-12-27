---
name: setup-mokksy
description: Use when a GitHub Actions workflow needs a mock HTTP or LLM API, when CI tests are flaky or need secrets because they call a live third-party API or sandbox, or when a workflow uses mokksy/setup-mokksy, MOKKSY_PORT or MOKKSY_BIN.
---

# Set up Mokksy in GitHub Actions

`mokksy/setup-mokksy` starts a mock HTTP server on the runner for the rest of the job. The job is done when the
**application's own tests** call the mock and CI fails on any request that no stub expected.

## Pick the setup

| The project | Do this |
|---|---|
| Tests run on the runner and need a mock server | Follow the steps below |
| Tests start Mokksy themselves through a client library | Use the action without `start-server`; it sets `MOKKSY_BIN` and `PATH` |
| The application runs in a service or Compose container | Use the [Docker image](https://mokksy.dev/docs/mokksy/docker/): this server listens on the runner's `127.0.0.1`, which other containers cannot reach |
| The runner is not Linux x64/arm64, macOS arm64 or Windows x64 | Stop and tell the user: there is no binary |

## Steps

1. Find the job that runs the tests, the test command, and the setting that holds the API's base URL. If the URL is
   hard-coded, read it from an environment variable and keep the current value as the default.
2. Write the stubs. Take reply shapes from the provider's documentation, a recorded reply or existing fixtures. If you
   only have the application's parser to go by, tell the user the shape is a guess.
3. Add the action after `actions/checkout`, pass the URL to the test step, and add the unmatched request check.
4. Replace API secrets in this job with a dummy value.
5. Run the same stubs and tests locally.

`mocks/shipping.yaml`, with the path relative to the repository root:

```yaml
stubs:
  - name: standard-quote
    method: GET
    path: /shipping/quote
    query: {country: US}
    respond:
      kind: raw
      body: {service: standard, amountCents: 500, currency: USD}
  - name: rate-limited
    method: GET
    path: /shipping/quote
    query: {country: DE}
    respond:
      kind: raw
      status: 429
      headers: {Retry-After: "1"}
      body: {error: rate_limited}
  - name: slow-quote
    method: GET
    path: /shipping/quote
    query: {country: CA}
    respond:
      kind: raw
      delayMs: 2000
      body: {service: standard, amountCents: 500, currency: USD}
```

Match the query, header or body value that selects each case on **every** stub. A stub with only a method and path also
answers requests the test did not expect, and the unmatched check cannot see them.

If the application has a request timeout, set `delayMs` above it and assert the timeout result. If it has none, tell the
user: a slow reply then only proves that the application waits.

For matchers, streams and LLM provider replies such as `openai.chat`,
see the [stub format](https://mokksy.dev/docs/mokksy/server/#stub-format).

Steps in the test job:

```yaml
- uses: actions/checkout@v7
- uses: mokksy/setup-mokksy@v1
  id: mokksy
  with:
    start-server: true
    stubs: mocks/shipping.yaml
- name: Run integration tests
  env:
    CARRIER_BASE_URL: http://127.0.0.1:${{ steps.mokksy.outputs.port }}
    CARRIER_API_KEY: test-key
  run: npm test
- name: Check for unexpected requests
  if: ${{ !cancelled() }}
  shell: bash
  run: |
    curl -fsS "http://127.0.0.1:$MOKKSY_PORT/__mokksy/unmatched" |
      jq -e 'map({method, path}), . == []'
```

The check prints only the method and path, because the full entries include request headers. Leave it out if a test
sends an unmatched request on purpose.

Run it locally ([install Mokksy](https://mokksy.dev/docs/mokksy/server/#run)):

```shell
mokksy --port 4242 --config mocks/shipping.yaml
# in another terminal
CARRIER_BASE_URL=http://127.0.0.1:4242 CARRIER_API_KEY=test-key npm test
curl -fsS http://127.0.0.1:4242/__mokksy/unmatched | jq -e 'map({method, path}), . == []'
```

## Settings to know

- The port is free and random by default. Read it from the `port` output or `MOKKSY_PORT`; do not assume 4242.
- When a job fails, the server log is printed and uploaded as a `mokksy-log-*` artifact without secret masking. Set
  `publish-logs: never` if requests can hold real secrets or personal data.
- All inputs: [action README](https://github.com/mokksy/setup-mokksy#inputs).

## Before you finish

- [ ] The test step runs the application's tests. A `curl` to the mock proves only that the mock is up.
- [ ] The tests pass locally against the mock, and the unmatched check prints `[]` and `true`.
- [ ] The base URL includes any path prefix the application expects, such as `/api`, and the stub paths match it.
- [ ] No test in this job needs the live API or a real secret.

Tell the user:

- which reply shapes you guessed;
- that nothing in this job checks the real provider any more, so a small scheduled live check is worth keeping;
- whether tests run without the base URL variable still call the live API;
- that the workflow itself has not run until they push it.
