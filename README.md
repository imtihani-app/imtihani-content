# imtihani-content

Public update channel for the imtihani Android app (`com.imtihani.app`).
Content only: a manifest plus question-bank packs. No code, no accounts, no tracking.

## URLs

- Manifest (this is the URL baked into the app):
  `https://github.com/imtihani-app/imtihani-content/releases/latest/download/latest.json`
- Mirror: `https://cdn.jsdelivr.net/gh/imtihani-app/imtihani-content@main/latest.json`
  (jsDelivr caches files, so a brand-new manifest can take up to ~12h to appear there)
- Pack: a per-release tag URL, immutable by construction, for example
  `https://github.com/imtihani-app/imtihani-content/releases/download/bank-p2-math-1-v1/pack-p2-math-1-v1.json`

## Layout

- `latest.json` - manifest, schema `imtihani-manifest-1`
- `packs/<pack>.json` - packs, schema `imtihani-pack-1`
- One GitHub Release per published pack version. The release tag is the pack's stable id and is also the
  jsDelivr tag for the same file.

## Publishing a new pack

1. Build the pack and the manifest with the app build's generator.
2. Commit `latest.json` and `packs/<pack>.json` to `main`.
3. Create a release tagged like `bank-p2-math-2-v1`, with both files as assets. The newest release is what
   `releases/latest/download/latest.json` serves, so the app picks it up.
4. Verify: the served pack's sha256 must equal the manifest's `sha256`, and its byte count must equal `bytes`.

Never edit a published pack in place; bump `packVersion` and publish a new tag instead. The app refuses a
pack that fails size, sha256 or per-question validation, so a bad upload cannot reach a child's exam.

Access: publishing uses a fine-grained token limited to this repository with Contents: read and write.
