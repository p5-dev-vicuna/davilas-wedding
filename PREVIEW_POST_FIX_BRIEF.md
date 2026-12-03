# Brief: fix branch-preview workflow — deploy endpoint is POST

The Branch preview workflow failed on branch `feat/gallery-card-place-line`
with: `deploy responded 405: {"message":"This endpoint has changed to a POST
request."}`. The Coolify beta now requires `POST /api/v1/deploy` with a JSON
body; the workflow still calls the old query-string form.

## Exact edit — `.github/workflows/branch-preview.yml`, lines ~207-209

Current:

```js
const deployed = await call(
  `/api/v1/deploy?uuid=${encodeURIComponent(appUuid)}&force=true`,
);
```

Replace with:

```js
const deployed = await call(`/api/v1/deploy`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ uuid: appUuid, force: true }),
});
```

Nothing else changes. The `call(path, options)` helper already spreads fetch
`options` (line 121-134), and the deployment-uuid parse right below
(`deployed.body?.deployments?.[0]?.deployment_uuid`) already matches the POST
response shape `{"deployments":[{"deployment_uuid":...}]}` — do not touch it.
Also update the nearby comment at line ~204 if it mentions the query-string
form ("Queue a full deploy" comment can stay).

## Constraints

- You are on branch `feat/gallery-card-place-line`. Commit to THIS branch —
  pushing it re-runs this same workflow from the pushed branch's tree, which
  is the self-test.
- Commit message: `fix: preview workflow uses POST /api/v1/deploy`
- Push the branch. NEVER merge to main, NEVER deploy manually. Do not start a
  dev server on port 3000 (occupied).
- bun (for lint/check hooks) is NOT on bash PATH: absolute path
  `C:/Users/glyph.DESKTOP-F8K8CPE/.bun/bin/bun.exe`.
