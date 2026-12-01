# Release History

## 0.2.0

### Breaking Changes

- The subscription and resource group no longer come from the azd environment
  or `AZURE_SUBSCRIPTION_ID` / `AZURE_RESOURCE_GROUP`. The subscription is
  picked (or passed with `-s`), and `-e` has no effect.
- There is no resource group step. The app picker lists every container app in
  the subscription, labelled with its resource group; `-g` still narrows it.

### Features Added

- The subscription and app pickers open with the filter focused, so typing
  narrows the list straight away.

## 0.1.0

### Features Added

- `azd shell`: a shell in a running container app, picked step by step —
  subscription, resource group, app, revision, replica, container — with
  Charm's huh. A step with one choice is skipped; every step has a flag.
- Inside an azd project the subscription and resource group come from the
  environment, and `--app` accepts the azd service name.
- `--command` runs something other than `/bin/sh`, including one-off commands.
  Piped stdin is sent to the container and ended with Ctrl-D.
- Terminal resizes follow the local terminal.
