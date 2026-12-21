# QuietPulse Heartbeat for GitHub Actions

Monitor scheduled GitHub Actions workflows with QuietPulse heartbeat pings. If a cron workflow stops running, runs too late, or fails before sending its heartbeat, QuietPulse can alert you through Telegram or webhooks.

This action is useful for:

- nightly backups
- scheduled imports and exports
- billing, reports, and cleanup jobs
- data sync workflows
- repository maintenance tasks
- any workflow triggered by `on.schedule`

## Test your first heartbeat

If your workflow didn't start at all, GitHub won't show a failed run. QuietPulse can alert on the missing completion signal. Follow the [missed-schedule guide](https://quietpulse.xyz/blog/github-actions-schedule-not-triggering-fix?utm_source=github&utm_medium=readme&utm_campaign=missed_workflow) for the full setup and troubleshooting.

1. Create a QuietPulse monitor with a **24-hour interval** and a **30-minute grace period** for the daily example below.
2. Copy the full ping URL into a repository secret named `QUIETPULSE_PING_URL` under **Settings → Secrets and variables → Actions**. The example uses `curl` with the full URL; it does not print the URL.
3. Save the example as `.github/workflows/quietpulse-smoke-test.yml` on the default branch. Use **Actions → QuietPulse heartbeat smoke test → Run workflow**, then confirm the last ping updated in QuietPulse.

```yaml
name: QuietPulse heartbeat smoke test

on:
  schedule:
    - cron: '17 2 * * *'
  workflow_dispatch:

permissions: {}

jobs:
  smoke-test:
    runs-on: ubuntu-latest
    steps:
      - name: Run a test task
        run: echo 'Smoke test complete'

      - name: Send the success heartbeat
        if: ${{ success() }}
        env:
          QUIETPULSE_PING_URL: ${{ secrets.QUIETPULSE_PING_URL }}
        run: curl --fail --silent --show-error --max-time 10 --output /dev/null "$QUIETPULSE_PING_URL"
```

This sample runs daily at 02:17 UTC. After confirming the ping, add the final heartbeat step to your existing workflow, after the job's critical work succeeds. A manual run verifies the integration, not the scheduled trigger.

## Why Heartbeat Monitoring?

GitHub Actions already shows failed workflow runs, but scheduled workflows can still fail quietly:

- the schedule does not trigger
- the workflow is disabled after repository inactivity
- a job is cancelled before the important step runs
- a secret or dependency changes
- a workflow succeeds but the business-critical command never happened

QuietPulse watches for the expected heartbeat. If the heartbeat does not arrive within the job's configured interval and grace period, it sends an alert.

## Published Action: `@v1`

The published `vadyak/quietpulse-actions@v1` uses `endpoint_token`, not `ping_url`. For the full URL, use the `curl` example above. If you already use `@v1`, put only the final segment of the ping URL in the `QUIETPULSE_ENDPOINT_TOKEN` repository secret. Never hard-code it in YAML.

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `endpoint_token` | Yes | - | Token from the end of the QuietPulse ping URL. |
| `timeout_seconds` | No | `10` | HTTP request timeout in seconds. |
| `grace_period_minutes` | No | `5` | Logged by `@v1`; configure the actual alert grace period in QuietPulse. |

```yaml
- name: Send the success heartbeat
  if: success()
  id: quietpulse
  uses: vadyak/quietpulse-actions@v1
  with:
    endpoint_token: ${{ secrets.QUIETPULSE_ENDPOINT_TOKEN }}
```

The released Action reports `status` (`success`, `failed`, or `error`), `http_status` when received, `message` on success, and `error` on failure. Unlike the `curl` example, `@v1` logs the request URL and relies on GitHub Actions secret masking for the token. Use the full-URL `curl` example if you want to avoid logging the endpoint URL.

## Troubleshooting

| Issue | What to check |
| --- | --- |
| `Input required and not supplied: endpoint_token` | Set the token-only secret and pass it as `endpoint_token` to the published Action, or use the full-URL `curl` example. |
| `404` or `Endpoint not found` | Confirm the QuietPulse job still exists and the URL or token is correct. |
| `403 Forbidden` | Check the URL or token in QuietPulse and update the GitHub secret if necessary. |
| `429 Too Many Requests` | Check the plan's rate limit and how often the job pings. |
| Timeout | Check network availability; adjust `--max-time` for `curl` or `timeout_seconds` for `@v1`. |

## Security

- Store the ping URL or token in GitHub Actions secrets; do not paste it into workflow YAML or logs.
- Send the normal heartbeat only after the critical work succeeds. If the run never starts or fails first, no success ping should be sent.
- For an independent failure notification, use a separate step that does not call the normal QuietPulse endpoint.

## Related

- QuietPulse: <https://quietpulse.xyz>
- [GitHub Actions schedule troubleshooting guide](https://quietpulse.xyz/blog/github-actions-schedule-not-triggering-fix?utm_source=github&utm_medium=readme&utm_campaign=missed_workflow)
- GitHub Actions monitoring guide: <https://quietpulse.xyz/blog/github-actions-monitoring-cron-fail-alerts>

## License

MIT
