# deall-app-versioning

## Before you merge a version file

`version.xml`, `version_staging.xml` and `version_dev.xml` hold the versions the app's update prompt reads. The app
reads them from `master`, so a merge into `master` is live at once: no build, tag or release branch sits in between.

- First read the open PRs into `master` and the newest commits on the file you change, so your merge does not undo
  another person's version change. Another PR open on the same file: agree the order in it.
- In `version.xml`, name a version only once its store (Google Play, App Store) serves it, for each `sparkle:os` you
  change; check `<sparkle:criticalUpdate>` too: it forces the update.
- Say in the PR who merges it. To undo it, revert the PR: the revert is live at once too.
