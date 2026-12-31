# notes-fa34

<!-- docs:faq:0adca12a -->
## FAQ

If something does not work on the first try, start with the checks below.

- Ports are busy: change the listen address for local runs only.
- Permission errors: verify file ownership in the working directory.
- Dependencies cannot be resolved: clear the local cache and retry.
<!-- /docs:faq:0adca12a -->

<!-- docs:deployment:c64ed2a8 -->
## Deployment

Roll out gradually and watch the logs before promoting a revision to every instance.

- Continue with the remaining instances once the first is healthy.
- Restart one instance and verify traffic.
- Prepare the configuration before the rollout.
<!-- /docs:deployment:c64ed2a8 -->
