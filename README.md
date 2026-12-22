# HRM and Recruitment release dashboard

[Open the dashboard](https://folderitinternal.github.io/erp-release-dashboard/).

The `site/` directory contains the initial public snapshot. The publishing workflow uses that snapshot when files in `site/` are pushed to `main`. Scheduled builds read live data from GitHub and Jira and publish to the same URL using the generator in the private `hrm-orchestrator` repository.

## Enable live refresh

1. Merge the generator and its `--require-live` option into `hrm-orchestrator/main`.
2. In the `release-tracker-refresh` environment, configure these Actions secrets using read-only integration credentials:

   | Secret | Required access |
   | --- | --- |
   | `RELEASE_TRACKER_GITHUB_TOKEN` | Read contents in `hrm-orchestrator` and the repositories listed in its release tracker documentation. Read pull requests in `product-specifications`. |
   | `RELEASE_TRACKER_JIRA_EMAIL` | Jira integration account with Browse Projects in Staff and Recruitment. |
   | `RELEASE_TRACKER_JIRA_API_TOKEN` | API token for that account on the Folder IT Jira Cloud site. |

3. Set the repository Actions variable `RELEASE_TRACKER_REFRESH_ENABLED` to `true`. GitHub runs the workflow every two hours. Check the first run under **Actions → Publish release dashboard**. A failed refresh leaves the last successful deployment online.

The GitHub Pages site is public. The hosted build uploads only the generated HTML and Markdown files. Standard GitHub-hosted runners are free for public repositories. GitHub may disable schedules after 60 days without repository activity.
