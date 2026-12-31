This does look like it may be related to the current GitHub Actions incident. There is an ongoing disruption affecting **Actions run start delays for self-hosted and larger runners**, and while your repository uses `ubuntu-latest` GitHub-hosted runners, the symptoms you described could still overlap with broader scheduling issues. Check the live status and updates here: [GitHub Status](https://stspg.io/8nth7qgx66br).

Based on what you shared, this is no longer pointing to a workflow configuration issue:

- the jobs use `runs-on: ubuntu-latest`
- the repository is public
- no self-hosted runners are configured
- both the default Pages workflow and a custom workflow are affected
- `runner_id: null` and `runner_name: null` indicate no runner has been assigned
- the run has remained queued for an extended period
- `cancel` and `force-cancel` returning `409` while the run still appears queued is consistent with a run being stuck or out of sync

A stuck or out-of-sync workflow run can remain queued or in progress after cancellation attempts, and self-service cancellation, including force cancellation, may not clear it. If the run remains blocked after checking the status incident, the next step is to contact us through [Support](https://support.github.com/contact) so the run can be reviewed and cleared if needed. This is the documented path when a run is stuck and cancellation does not work. See **[Troubleshooting workflows](https://docs.github.com/en/actions/how-tos/troubleshoot-workflows)**.

When you open the ticket, include:

1. The affected repository URL: `https://github.com/kagort/tea_peaks_talks`
2. The stuck workflow run URL for `52818836924`
3. The fact that both standard cancel and force-cancel return HTTP `409`
4. The exact error message:

```text
Cannot cancel a workflow re-run that has not yet queued.
```

5. That `runner_id` and `runner_name` are `null`
6. That both the GitHub Pages workflow and your custom workflow are affected

For Actions tickets, it also helps to include the workflow run URL, the workflow YAML as a `.txt` attachment, and any downloaded logs if available. See **[Getting help from GitHub Support about GitHub Actions](https://docs.github.com/en/actions/how-tos/get-support)**.

I can’t investigate backend scheduler state or clear runs from here, but given the queued state, null runner assignment, and failed cancel behavior, this is the right point to use [https://support.github.com/contact](https://support.github.com/contact) for manual review.
