# HRM and Recruitment release dashboard

[Open the dashboard](https://folderitinternal.github.io/hrm-release-dashboard/).

The `site/` directory contains the initial public snapshot. The publishing workflow uses that snapshot when files in `site/` are pushed to `main`. Scheduled builds read live data from GitHub and Jira and publish to the same URL using the generator in the private `hrm-orchestrator` repository.

## Enable live refresh

1. Merge the [orchestrator pull request](https://github.com/FolderITInternal/hrm-orchestrator/pull/13) into `main`.
2. In the [repository's environments](https://github.com/FolderITInternal/hrm-release-dashboard/settings/environments), open `release-tracker-refresh` and configure these Actions secrets using read-only integration credentials:

   | Secret | Required access |
   | --- | --- |
   | `RELEASE_TRACKER_GITHUB_TOKEN` | Read contents in `hrm-orchestrator`, `product-specifications` and the dashboard's component repositories. Read pull requests in `product-specifications`. |
   | `RELEASE_TRACKER_JIRA_API_TOKEN` | Scoped API token with `read:jira-work` for a Jira service account with Browse Projects in Staff and Recruitment. |

   The release inventory excludes `erp-infra-deployment` and `erp-ms-person`. A fine-grained GitHub token that is pending organization approval can read public resources only.

3. GitHub runs the workflow every two hours. It waits for both credentials before trying its first refresh. The Jira site ID is stored separately in the environment variable `RELEASE_TRACKER_JIRA_CLOUD_ID`. Check the first run under **Actions → Publish release dashboard**. A failed refresh leaves the last successful deployment online.

To redeploy the checked-in snapshot, run the publishing workflow with `publish_snapshot` enabled. Scheduled runs always refresh from live sources.

The GitHub Pages site is public. The hosted build uploads only the generated HTML and Markdown files. Standard GitHub-hosted runners are free for public repositories. GitHub may disable schedules after 60 days without repository activity.
