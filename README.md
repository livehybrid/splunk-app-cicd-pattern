# Splunk App CI/CD Pattern

[![Splunk App CI/CD](https://github.com/livehybrid/splunk-app-cicd-pattern/actions/workflows/splunk-app-ci.yml/badge.svg)](https://github.com/livehybrid/splunk-app-cicd-pattern/actions/workflows/splunk-app-ci.yml)

A minimal Splunk add-on wired to a working build, test and ship pipeline.

The add-on is deliberately trivial: one custom search command that returns a
single event. **The pipeline is the point.** Clone this, swap the add-on for
yours, and every change builds, gets vetted and ships itself.

Presented at Splunk .conf26 in **DEV1036 — Build, Test, and Ship**
(Will Searle, Octamis / SplunkTrust · Ben Lovley, Splunk).

## The pattern

```
  Commit / PR  ->  ucc-gen build  ->  AppInspect  ->  package  ->  publish
                                     cloud+future     + commit     release /
                                                        hash       Splunkbase
```

Every step is something you already do by hand. All that changes is that it now
happens the same way, every time, without you.

| Stage | What runs | When |
|-------|-----------|------|
| **Build** | `ucc-gen build` against `package/` | every push and PR |
| **Test** | AppInspect CLI, tags `cloud,future,private_victoria` | every push and PR |
| **Test (deep)** | AppInspect API, the same vetting Splunkbase runs | opt-in, see below |
| **Package** | tarball stamped `<version>+<short commit hash>` | every push and PR |
| **Ship** | GitHub release with the tarball attached | only on a `v*.*.*` tag |
| **Ship (Splunkbase)** | upload, Splunkbase validation, then public | opt-in, on a `v*.*.*` tag, see below |

Pushing the tag is the human decision. Splunkbase publishing is off until you
switch it on, and even then a release only goes public after the AppInspect API
leg and Splunkbase's own validation have both passed.

One file drives all of it: [`.github/workflows/splunk-app-ci.yml`](.github/workflows/splunk-app-ci.yml).
The test and ship stages are reusable workflows kept in
[`livehybrid/deploy-splunk-app-action`](https://github.com/livehybrid/deploy-splunk-app-action),
so every add-on you own gets the same gates from one place.

## Use it for your own add-on

1. Click **Use this template**, or clone it.
2. Replace `package/` and `globalConfig.json` with your add-on.
3. Search and replace `TA-cicd-pattern` with your add-on's name (it appears in
   the workflow's build and tarball steps).
4. Push. The build and AppInspect legs work immediately, with no credentials.
5. Tag `v1.0.0` when you want a release.

### Optional: the AppInspect API leg

The API leg runs the same vetting Splunkbase runs, which needs Splunkbase
credentials. It is off by default so a fresh clone stays green. To enable it:

- add repository secrets `SPLUNKBASE_USERNAME` and `SPLUNKBASE_PASSWORD`
- add repository **variable** `APPINSPECT_API` = `true`

Left unset, that job skips and the rest of the pipeline is unaffected.

### Optional: publish to Splunkbase

The `publish-splunkbase` job uploads each tagged release to your app's
existing Splunkbase listing. It needs the AppInspect API leg above, plus:

- repository **variable** `SPLUNKBASE_APP_ID` = the number in your listing's URL
- repository **variable** `SPLUNKBASE_PUBLISH_ENABLED` = `true`

The listing has to exist first: create the app's first release in the
Splunkbase UI. After that, every `v*.*.*` tag goes up on its own:

1. It checks the listing before sending anything: the package's app id must
   match, the listing must not be archived, and the version must be newer than
   what is published. A version that is already there counts as success, so
   re-running a pipeline is harmless.
2. It uploads the release **hidden** and waits for Splunkbase's validation.
3. Only on a pass does it make the release public and set it as the latest.

A failed validation leaves a hidden release you can delete; a public release
can never be deleted or replaced, which is why that step is last. Edit
`splunk_versions` in the workflow to the Splunk versions you actually test.

To publish a release that already exists, or to rehearse with a dry run, use
**Actions > Publish a release to Splunkbase** (`splunkbase-publish.yml`).

### Run the same checks locally

```bash
pip install splunk-appinspect
ucc-gen build --source package --ta-version 1.0.0
splunk-appinspect inspect output/TA-cicd-pattern --included-tags cloud,future
```

Same tags as CI, so a local pass means a CI pass.

## Things worth knowing

Four things that cost everyone a red build once:

- **`included-tags` is where the value is.** `cloud` answers "will this run on
  Splunk Cloud?". `future` answers "what is about to break?". The `future` tag is
  the one people miss, and it is the one that warns you about a platform Python
  move before it reaches a customer.
- **AppInspect rejects group-writable files.** 775 and 664 fail the check. The
  build normalises to 755 for directories and 644 for files before packaging.
- **Pin your Python.** The build pins the runner to 3.13,
  `globalConfig.json` sets `supportedPythonVersion` to 3.13 (ucc-gen writes it
  into the REST handler as `python.required`) and
  `package/default/commands.conf` sets `python.version = python3` and
  `python.required = 3.13`. AppInspect rejects a missing `python.required` and
  rejects 3.9. A platform bump should be a decision, not a surprise.
- **Gate publishing on a tag.** The release job is conditioned on
  `refs/tags/v*`, so a stray commit to a branch cannot ship an add-on.
- **`ucc-gen build` rewrites `globalConfig.json` in place**, stamping in the
  version you passed. Harmless in CI on a throwaway checkout, but a local
  build will leave your working copy dirty. Do not commit that.

## What this repo is not

It does not deploy to a Splunk stack. Installing onto a real Cloud-shaped
Splunk is a separate, optional stage and deliberately not part of this pattern:
the build, vet and ship legs above need no Splunk instance, no credentials and
no allowlisted egress IP, which is what makes them safe to copy as-is.

## Licence

Apache-2.0. See [LICENSE](LICENSE).
