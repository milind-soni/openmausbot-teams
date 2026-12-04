---
name: verify-cloudflare-worker-deployment
description: Verify live Worker revisions and advise on Git builds.
---

# Verify Cloudflare Worker Deployment

Compare a GitLab branch head with the versions receiving traffic on a Cloudflare Worker. This skill covers read-only verification of deployment state. It also covers preparing Workers Builds settings for an existing Worker without applying them.

## When to Use

- “Has the Worker deployed the updated branch?”
- “Which commit is live on this hostname?”
- “What Path and build, deploy, and preview commands should I enter when connecting GitLab to this Worker?”
- When a verified release or deployment receipt is needed to establish when a production change became live.

## Procedure

1. Use `gitlab.get_branch` to record the requested branch’s head SHA. Use `gitlab.get_repository_file_raw` at that ref to inspect the project’s Wrangler configuration and `.gitlab-ci.yml` as needed. Pass the project ID as a string. Confirm the hostname, Worker name and environment before comparing versions.
2. Use `COMPOSIO_SEARCH_TOOLS` and `COMPOSIO_GET_TOOL_SCHEMAS` to discover the Cloudflare tools. Run `CLOUDFLARE_LIST_WORKER_DEPLOYMENTS` through `COMPOSIO_MULTI_EXECUTE_TOOL` for the identified Worker. Read the active deployment and its traffic allocation.
3. Run `CLOUDFLARE_GET_WORKER_SCRIPT_VERSION` through `COMPOSIO_MULTI_EXECUTE_TOOL` for each version with a nonzero traffic allocation. Compare its source commit with the requested SHA. If source provenance is missing or ambiguous, report what remains unverified.
4. Use `gitlab.list_pipeline_jobs` when CI is relevant to the answer. Check whether the pipeline included a deployment job. Lead with yes, no, partial rollout, or unverified, followed by the check time, live version and source commit, traffic share, expected SHA, and links to the deployment and relevant GitLab evidence.
5. When exact production first-live time is requested, obtain the production deployment job or release receipt and tie it to the relevant commit and Worker version. Treat merge commit timestamps as merge evidence only, not production deployment evidence. If the receipt is unavailable, state that deployment time remains unverified and use the earliest verified live observation as the conservative anchor for follow-up comparisons.
6. For a GitLab connection settings request, use step 1 to identify the Worker and production branch. Run steps 2–4 if live state is also in scope. Use `gitlab.get_repository_file_raw` at the recorded SHA to inspect `package.json`, the lockfile, workspace and registry configuration, and the repository’s deployment guide. Check current Cloudflare Workers Builds documentation for the root directory, dependency installation, and branch previews.
7. Give the Worker and production branch, then a paste-ready table for Path, Build command, Deploy command, and Preview command. Derive Path from the directory where all commands must run and confirm it resolves the Wrangler config and package workspace. For a pnpm repository with Wrangler installed locally, use `pnpm exec wrangler deploy` and `pnpm exec wrangler preview` when supported by the project’s Wrangler version. Derive the build command from the repository scripts and installation requirements.
8. Check whether a clean checkout has every required build input and whether preview D1 and R2 bindings have separate resources. For private npm dependencies that require registry setup before installation, confirm Cloudflare supports `SKIP_DEPENDENCY_INSTALL=1`, configure the registry to reference a build secret, then run `pnpm install --frozen-lockfile` before the build script for pnpm projects. State which prerequisites must be in place before enabling automatic deploys or previews. Cite the repository and vendor evidence and state whether a Cloudflare build was tested.
9. When parity remains blocked on role-owned access or deployment evidence, name the owner, specify the exact receipt or access status needed, and record the next technical check after it is supplied. Keep the handoff in the existing thread when one is available; do not treat an identified blocker as a completed follow-up.

## Pitfalls

- Verify traffic allocation before calling a version live, because the newest uploaded version may receive no traffic.
- Use Cloudflare deployment and version records to establish live state, because a green GitLab pipeline only establishes that its configured jobs passed.
- Check ignored or externally supplied assets against a clean checkout, because an otherwise successful build can ship with missing assets.
- Do not infer production deployment time from a merge timestamp or a live observation, because neither establishes the exact deployment receipt.
- Keep Search Console or other downstream outcome claims unverified until the relevant read-only results have been checked, because deployment evidence does not establish those outcomes.

## Verification

Account for every version receiving traffic on the requested hostname and compare its recorded source commit with the requested branch head. The reported conclusion must match the traffic split and the available commit evidence. For settings advice, check every field against the selected GitLab commit and current Workers Builds documentation, and identify any prerequisite that still prevents a clean build or isolated preview. For release timing, identify the production receipt or explicitly state that the exact time remains unverified and give the conservative observation anchor.