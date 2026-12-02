# Release notes assets

Images and GIFs referenced from the release notes (`release.md` and the archived
`release-*.qmd` files) live here so they are version-controlled alongside the
notes that use them.

## How these reach the CDN

After a change under `release-notes/assets/` is merged to `main`, start the
[`website-publish-assets-videos.yml`](https://github.com/posit-dev/positron-builds/actions/workflows/website-publish-assets-videos.yml)
workflow in `posit-dev/positron-builds` (an internal repository) and select
"assets". It syncs this directory to S3 and invalidates the CloudFront cache.
The sync is additive: it uploads new or changed files and never deletes existing
ones. The workflow does not run on a merge: this repository is public, so the
AWS roles do not trust it. To publish to the `staging` or `dailies` channel,
select that channel when you start the workflow.

You can merge an assets-only change first, start the workflow, then author the
release notes against the live CDN URL and preview the real rendering.

## Naming and referencing

Name files `<year>-<month>-<slug>.<ext>`, for example `2026-06-posit-assistant.gif`.

Reference them with the absolute CDN URL (not a relative path), centered with a
`<p align="center">` wrapper:

```html
<p align="center"><img src="https://cdn.posit.co/positron/releases/release-notes/assets/2026-06-posit-assistant.gif" alt="Describe the image"></p>
```

This file is excluded from the S3 sync.
