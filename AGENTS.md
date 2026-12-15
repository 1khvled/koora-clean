# AGENTS.md

## Status: Telegram posting retired (2026-12-15)

`@messistatdotcom` posting and EventBridge schedule `koora-trigger-schedule` (`eu-north-1`) were retired on 2026-12-15 (`State: DISABLED`, GitHub Actions Telegram workflows disabled, `scripts/tg_config.json` `target_chat` cleared).

## Telegram posting is scheduled from AWS (since 2026-12-01)

`telegram-news.yml` is dispatched by AWS. GitHub's own cron is not used, and the old cron-job.org job has been paused.

- EventBridge Scheduler `koora-trigger-schedule`: `cron(0/5 * * * ? *)`, Region eu-north-1, 0 retries.
- Lambda `koora-trigger` -> GitHub `workflow_dispatch` of `telegram-news.yml` on `main`.
- It skips when the latest run is queued / in_progress / waiting / requested / pending.
- Token: AWS Secrets Manager secret `koora/github-dispatch`.

## Hard rules

1. **Do not add another scheduler.** No cron-job.org job, no Windows Startup entry, no Task Scheduler job. The Lambda already skips while a run is active, so extra triggers cause queue pile-ups rather than extra posts.
2. **The night throttle lives in the Lambda, not in the workflow.** `telegram-news.yml` has a "Night throttle" step that returns early for `workflow_dispatch`, so it has never applied to the AWS trigger (or to cron-job.org before it). Real behaviour is enforced by `_quiet_slot()` in `koora-trigger`: between 03:00 and 10:00 Algiers, posts happen only at :00 and :30; outside that window every 5 minutes.
   Do not "fix" the workflow step on its own. The Lambda dispatches at about :00:43, so a run starting ~20 s later reads minute `01` and the workflow check would skip the very post it was meant to allow. Fixing both would double-gate and can silence the night posts entirely.
3. **Never set `ReservedConcurrentExecutions` on the Lambda.** This account's concurrency limit is 5, so reserving even 1 fails.
4. **This repository is public.** Keep AWS account IDs, ARNs, tokens and channel secrets out of commits.
5. The trigger token is a `gho_` OAuth token from the `gh` CLI. If it is revoked, posting stops silently. Prefer a fine-grained PAT with **Actions: write**.

## Verify

    aws scheduler get-schedule --name koora-trigger-schedule --region eu-north-1 --query '[State,ScheduleExpression]' --output text
    aws logs tail /aws/lambda/koora-trigger --since 15m --region eu-north-1
    gh run list --repo 1khvled/koora-clean --workflow telegram-news.yml --limit 5 --json event,conclusion

Healthy: recent runs are `workflow_dispatch` at roughly :00:43 / :05:43 / :10:43, and the Lambda log shows `dispatched ... HTTP 204` or `skip: run ... is in_progress`. During 03:00-10:00 Algiers you should also see `night throttle: quiet slot, skipping dispatch`.

## Rollback

- Stop AWS: delete the EventBridge schedule. Nothing in the repo needs to change; re-enable the cron-job.org job only if you intend to hand scheduling back.
