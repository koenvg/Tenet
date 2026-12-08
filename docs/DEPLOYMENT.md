# Deploy the public website

Tenet's public Railway website service is retired as of **2026-12-07**, and no public deployment is live. Use this guide from a developer checkout to build and check the website locally, or to review the [launch and retirement record](#launch-record) before proposing a new deployment. Do not provision a hosting project or deploy the website without separate operator authorization.

The React website uses the shared shadcn/ui component source in `web/`, and its server stays separate from the Bun application and local decision inspector. Local checks are supported and CI-tested, and they need Docker, curl, and Node 22+. The container builds React assets with Bun and locked dependencies. Host checks run offline and need no evaluator API keys, database, or persistent volume.

## Build and verify locally

This check uses a disposable local container. It makes no evaluator requests and does not deploy a public website service. Docker may download Bun and Caddy images and build dependencies.

1. From the repository root, build and start the check container:

   ```sh
   docker build -t tenet-site:check -f site/Dockerfile .
   docker run --rm -d --name tenet-site-check -e PORT=9090 -p 127.0.0.1:18765:9090 tenet-site:check
   ```

2. Wait for HTTP readiness, then run the full smoke check:

   ```sh
   curl --fail --silent --show-error --retry 10 --retry-all-errors --retry-delay 1 --max-time 5 --retry-max-time 30 http://127.0.0.1:18765/ > /dev/null
   node site/smoke.mjs http://127.0.0.1:18765
   ```

   Success prints `PASS:` with the number of website HTTP checks. The container listens on `PORT`, default 8080. This example uses 9090 to check Railway-style port injection. [Website CI](../.github/workflows/site.yml) runs these build and HTTP checks separately from application and inspector CI.

3. Remove only the disposable check container, even if the check fails:

   ```sh
   docker rm -f tenet-site-check
   ```

### Check React pages in a browser

This optional checkout check needs Bun 1.3.14+, Node 22+, local dependencies and disposable Chromium. It tests static pages with JavaScript disabled, hydration, keyboard controls, motion preferences and desktop/mobile layout. It makes no evaluator requests.

From the repository root, run:

```sh
bun install --frozen-lockfile
bunx playwright install chromium
bun run site:check
bun run site:test
```

Success means both checks exit zero. If Chromium cannot start, install its system libraries with `bunx playwright install --with-deps chromium` on Linux. These checks do not deploy the website.

### Keep the public file list closed

Caddy serves only the generated `site/dist/` output: prerendered `index.html` and `docs.html`, built JavaScript and CSS in `assets/`, the two public font files, and `THIRD_PARTY_NOTICES.txt`. React hydrates the pages in the browser; text, navigation and native disclosures still work without JavaScript. The Dockerfile-specific build context allowlist excludes policies and recordings. Never copy the repository or the whole `site/` directory into the web root.

Deployment configuration, design notes, test scripts, application source, and assessment records are not public assets. Missing paths and asset directory requests return 404. There is no SPA fallback or directory browsing. Caddy's admin API and automatic HTTPS are disabled, because an upstream hosting proxy terminates public TLS.

## A website check fails

- **Local container cannot start.** Check Docker, the name `tenet-site-check`, and host port 18765. Do not remove an unrelated container to free the name or port.
- **Local HTTP check fails.** Inspect `docker logs tenet-site-check` before removing the check container. Use the smoke failure to find the affected response.

## Redeploy later

No public website host is currently active. Obtain separate operator authorization before provisioning a hosting project, connecting GitHub, enabling autodeploy, generating a domain, or deploying. Hosting actions send repository source and settings to the provider and can incur billing costs. Documentation approval does not authorize deployment.

Keep these requirements in any separately authorized launch:

- Build `site/Dockerfile` from the repository root `/`, not `/site`, so the build can copy `package.json`, `bun.lock`, `bb-plugin-tenet-status/package.json`, `site/`, `web/`, and `third-party/web/`.
- Keep the public server separate from the Bun application and local decision inspector, and serve only generated `site/dist/` assets.
- Route public traffic to the container's injected `PORT`, default 8080, probe `/` for deployment readiness, and require [Website CI](../.github/workflows/site.yml) to pass before autodeploy.
- Do not select `site/railway.toml` on Railway. Railway's documentation checked on 2026-10-24 states that legacy config-as-code files stop being read on **2026-12-01**, so `site/railway.toml` stays in the repository only as a legacy reference.

### Verify a separately authorized host

Obtain separate authorization before running live checks against a future public host. The smoke check and browser send read requests to the public host, including paths that must return 404, and can incur hosting usage. These reads do not authorize deployment or configuration changes.

1. From the repository root, replace `https://example.invalid` with the authorized public URL and run the smoke check:

   ```sh
   node site/smoke.mjs https://example.invalid
   ```

   Expect `PASS:` in the output. The check covers homepage and docs content, navigation, CSS and font responses, MIME types, font signatures, and 404 responses for non-public paths.

2. In a browser, open the homepage, follow Docs and Home, and confirm that CSS and fonts load without network errors. A `/` readiness probe does not replace this check.
3. Update [the launch record](#launch-record) with the public URL, host project and service IDs, deployment ID, deployed Git revision, effective settings, and check results.

## Launch record

### Retirement on 2026-12-07

Verified on **2026-12-07** after owner approval in the [retirement thread](bbthread://thr_uwfbpyriwv):

- Deleted Railway project `Tenet`, ID `d574d512-5f50-4a34-9cb7-ec0b8b2f3257`, in `koenvg's Projects` via `railway delete --project d574d512-5f50-4a34-9cb7-ec0b8b2f3257 --yes --json`.
- The deleted project contained one `production` environment, ID `e60873f8-21bc-419f-9aff-3d90251fca9d`, one `website` service, ID `e4d603dd-6809-4813-9d26-133f7e7aa288`, and no volumes.
- Before deletion, deployment `34c55fd3-1e0c-461f-9ba8-5a22427d8930` was active at `https://website-production-b64d.up.railway.app` with status `SUCCESS`, deployed `2026-11-24T20:55:58.262Z`. Serverless Sleep was off, `sleepApplication` set to `false`, and the URL returned `HTTP 200`.
- After the deletion request, Railway removed the active deployment, and `https://website-production-b64d.up.railway.app` returned `HTTP 404` with `x-railway-fallback: true`. Railway set `deletedAt` to `2026-12-09T22:05:15.184Z` for final purge after its 48-hour soft-delete window.
- Local website checks and [Website CI](../.github/workflows/site.yml) remain unaffected.

### Historical state on 2026-10-24

The dedicated Railway project `Tenet`, ID `d574d512-5f50-4a34-9cb7-ec0b8b2f3257`, was created in `koenvg's Projects` with owner approval. The original launch did not request or perform a plan upgrade.

Verified on **2026-10-24** from Railway service status, deployment metadata, Settings, and GitHub check results before the project was retired:

- Environment `production`, ID `e60873f8-21bc-419f-9aff-3d90251fca9d`.
- Service `website`, ID `e4d603dd-6809-4813-9d26-133f7e7aa288`.
- Public URL `https://website-production-b64d.up.railway.app`.
- Active deployment `69f51b56-cad7-4f13-97fe-19fe1a9737e5`, status `SUCCESS`, created `2026-10-23T10:25:26.490Z`.
- Deployed `main` revision [`4579b3fcc3ca646e596ab3627bf5cc49b41dc09b`](https://github.com/koenvg/Tenet/commit/4579b3fcc3ca646e596ab3627bf5cc49b41dc09b). The newer `b2ec5a980452804548ff41d4d7b1246730939b4a` deployment was `SKIPPED` because no watched files changed.
- Recorded build settings used repository `koenvg/Tenet` on `main`, root `/`, Dockerfile `site/Dockerfile`, and watch paths `/site/**`, `/web/**`, `/third-party/web/**`, `/package.json`, and `/bun.lock`.
- Recorded runtime settings used a `/` health check with a 30-second timeout, on-failure restart with at most 3 retries, 1 replica in US East Virginia, no start command override, and no config-file path. Railway saved these settings directly in the dashboard.
- Autodeploy and Wait for CI were enabled. GitHub reported successful [Website container](https://github.com/koenvg/Tenet/actions/runs/39938995586/job/120365491120) and [Offline validation](https://github.com/koenvg/Tenet/actions/runs/39938995612/job/120365491089) checks for the deployed revision. These results and the enabled setting did not alone prove the historical order of CI and deployment.

That 2026-10-24 inspection did not deploy, change infrastructure, or rerun public HTTP or browser checks. Railway's `SUCCESS` status was not a fresh public-site smoke result. Keep the historical public check below separate from the retired deployment state.

### Recovery history

On **2026-10-16**, the authorized recovery corrected the build root from `/site` to `/` and expanded the watch paths to the baseline recorded above. Deployment `1f91f601-1746-4909-93dc-144a6ad41b22` ran revision `3cc151273c63cc5a88e97ce02d365a83d792c314`. The retained command output records `PASS: 26 website HTTP checks` against the same domain. The legacy config-file path did not persist, so the recovery saved settings directly. No source, domain, or billing changes were reported.

The [internal recovery thread](bbthread://thr_mtg9r6ii75) retains the authorization and command evidence. Railway history marked that recovered deployment `REMOVED`. The earlier failed deployment `1d9a0553-d8a8-4744-8a09-8c17118c8c4e`, created 2026-10-15, records root `/site`.

## Reference documentation

Checked on 2026-10-24 for the retired Railway setup:

- [Isolated monorepos, root directory, config path, and watch paths](https://docs.railway.com/guides/monorepo)
- [Legacy Config as Code and configuration sources](https://docs.railway.com/guides/config-as-code)
- [Infrastructure as Code and the legacy retirement deadline](https://docs.railway.com/infrastructure-as-code)
- [Health check port and hostname](https://docs.railway.com/guides/healthchecks)
- [GitHub autodeploy and Wait for CI](https://docs.railway.com/guides/github-autodeploys)
