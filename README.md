# fork-sync

Workaround to keep this fork of [grafana/business-charts](https://github.com/grafana/business-charts) up to date. This
branch holds only the sync workflow; the actual repository is every other branch (`main` and the rest), copied
unchanged from the original.

- `.github/workflows/fork-sync.yml` runs once a day (and on demand under *Actions*) and copies all branches and tags of
  the original into this fork. Branches and tags deleted in the original stay here.
- It needs the repository secret `FORK_SYNC_TOKEN`: a fine-grained personal access token for this repository only, with
  read and write access to *Contents* and *Workflows*.
- The workflows of the original are switched off in this fork by the sync, and their runs are cancelled: they would
  run without the secrets of the original.
