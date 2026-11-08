# Consentinel Consent Check

Fail the build when a release adds a tracker that fires after visitors opt out.

Most consent breaks ship with a release: a new tag in Google Tag Manager, a theme update, an app install. This action scans your live site right after you deploy, with consent refused and with Global Privacy Control on. If the release added a tracker that ignores the opt-out, the job fails and the summary shows the fix, down to the exact Google Tag Manager tag to change.

## Setup

1. Sign up at [getconsentinel.com](https://www.getconsentinel.com) and add your site.
2. Open the site and copy the URL under **Scan after every deploy**.
3. In GitHub, save it as a repository secret named `CONSENTINEL_DEPLOY_HOOK`.
4. Add this step after your deploy step:

```yaml
- name: Consent check
  uses: ConsentinelHQ/consent-check@v1
  with:
    hook-url: ${{ secrets.CONSENTINEL_DEPLOY_HOOK }}
```

## What you get

- A failed job when a release adds a critical finding that wasn't in recent scans
- A job summary listing each new finding, the fix, and the Google Tag Manager tag behind it
- A link to the full report, with the request or cookie that proves each finding

The first scan of a site is a baseline: nothing to compare against, so it passes.

## Inputs

| Input             | Default | What it does                                                                                                      |
| ----------------- | ------- | ----------------------------------------------------------------------------------------------------------------- |
| `hook-url`        |         | Your deploy URL. Required. Keep it in a secret.                                                                   |
| `fail-on`         | `new`   | `new` fails on critical findings that weren't in recent scans. `any` fails on any critical. `never` only reports. |
| `wait`            | `true`  | `false` starts the scan and moves on. You still get the email alert.                                              |
| `timeout-minutes` | `15`    | How long to wait for the result.                                                                                  |
| `fail-on-error`   | `false` | Fail the job if the scan can't run. Off by default, so a problem on our side never blocks a deploy.               |

## Outputs

| Output         | Value                                                   |
| -------------- | ------------------------------------------------------- |
| `scan-id`      | The scan ID                                             |
| `report-url`   | Link to the full report                                 |
| `verdict`      | `pass`, `fail`, `baseline`, `error`, or `started`       |
| `new-critical` | Number of new critical findings                         |

## Examples

Fail on any critical finding, not just new ones:

```yaml
- uses: ConsentinelHQ/consent-check@v1
  with:
    hook-url: ${{ secrets.CONSENTINEL_DEPLOY_HOOK }}
    fail-on: any
```

Start the scan without waiting (alerts still go to email, Slack, Teams or Jira):

```yaml
- uses: ConsentinelHQ/consent-check@v1
  with:
    hook-url: ${{ secrets.CONSENTINEL_DEPLOY_HOOK }}
    wait: false
```

## Requirements

A Consentinel Monitoring, Growth or Agency plan. Runs on Linux and macOS runners, which include `curl` and `jq`.

## Support

Questions or problems: [getconsentinel.com/contact](https://www.getconsentinel.com/contact).
