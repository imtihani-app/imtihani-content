# imtihani-content

Public update channel for the imtihani Android app (`com.imtihani.app`).
Content only: a manifest plus question-bank packs. No code, no accounts, no tracking.

## URLs

- Manifest (the URL baked into the app): `https://github.com/imtihani-app/imtihani-content/releases/latest/download/latest.json`
- Manifest mirror: `https://cdn.jsdelivr.net/gh/imtihani-app/imtihani-content@main/latest.json`
- Packs (what the manifest points at, CORS-served): `https://cdn.jsdelivr.net/gh/imtihani-app/imtihani-content@main/packs/<pack>.json`

Release assets come back as `application/octet-stream`; jsDelivr returns `application/json` with
`access-control-allow-origin: *`. The app must parse the body as JSON whatever the content type says.

## Layout

- `latest.json` - manifest, schema `imtihani-manifest-1`
- `packs/<pack>.json` - packs, schema `imtihani-pack-1`, one file per published pack version, never overwritten
- One GitHub Release per published pack version. The release tag is the pack's stable id.

## Publishing a new pack (runbook)

Sign in to GitHub as `imtihani-app`. Do the steps in this order.

1. Build the pack. `packVersion` must be higher than the published one; the app ignores a pack that is not newer.
2. Generate the pack and the manifest with the app build's generator, using
   `--base-url https://cdn.jsdelivr.net/gh/imtihani-app/imtihani-content@main/packs`
   so the manifest's `url` is the jsDelivr path. Check the manifest's `sha256` and `bytes` against the generated file.
3. Open `https://github.com/imtihani-app/imtihani-content/upload/main` and upload `packs/<pack>.json` under the `packs` folder.
   Use a new file name for a new version; never overwrite an existing pack file. Commit to `main`.
4. Upload `latest.json` the same way (this one does overwrite). Commit to `main`.
5. Releases -> "Draft a new release". Create a new tag such as `bank-p2-math-2-v1` - never reuse an existing tag.
   Target `main`. Attach both `latest.json` and the pack file. Leave draft and prerelease off and set it as the latest
   release. Publish.
6. If you corrected `latest.json` on an existing release instead: open that release, delete the old `latest.json`
   asset, attach the new one, then Update release.

Verify, from any client, no sign-in:

7. `curl -sSL https://github.com/imtihani-app/imtihani-content/releases/latest/download/latest.json | jq .`
   The `url` must be the jsDelivr pack URL and `sha256` must be the new pack's.
8. `curl -sSL "<url from the manifest>" -o pack.json` then `sha256sum pack.json` and `wc -c pack.json`:
   they must equal the manifest's `sha256` and `bytes`.
9. Mirror check: `curl -sSL https://cdn.jsdelivr.net/gh/imtihani-app/imtihani-content@main/latest.json | jq '.packs[0]'`
   jsDelivr caches for up to 12 hours, so a brand-new manifest can lag there; the release URL is never cached.

## Rules

- Never edit a published pack in place. Bump `packVersion`, use a new file name, use a new tag.
- Keep old packs in `packs/`. The manifest's `sha256` pins the bytes, and the app rejects a file that does not match.
- The app refuses a pack that fails size, sha256, JSON parse or per-question validation, so a bad upload cannot
  reach a child's exam. A failed update leaves the installed pack untouched.
- Publish through the browser. The repo token in the vault is for API use by a human and cannot be read back by an
  agent, so an automated publish uses the signed-in browser session, not the token.
