# app-ci

The CI files every NexPatch hosted app repository starts with, and nothing
else: `.github/` (the app workflow `app.yml`, release-please, the pull
request template) and `.githooks/`. NexPatch's app bridge creates each new
`NexPatch/app-<name>` repository from this template (infra plan 036); the
app itself comes from [NexPatch/app-template](https://github.com/NexPatch/app-template)
through `nexpatch-app new`.

**Do not edit these files here.** They are a copy of app-template's
`base/dot-github/` and `base/dot-githooks/`; app-template's CI fails when
the two differ. Change them in app-template, then copy them here in the
same change.
