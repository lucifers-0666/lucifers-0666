# Profile Metrics

The latest manual run (48936135473) skipped the Metrics step because METRICS_TOKEN resolved to an empty string. The former reminder step made the job appear successful. The current workflow fails explicitly in that case.

1. Open https://github.com/lucifers-0666/lucifers-0666/settings/secrets/actions and create a **repository secret** named METRICS_TOKEN. Do not use the Variables tab, an environment secret, or a secret on another repository.
2. Use a classic personal access token with no additional scopes initially; do not grant private repository access without reviewing the third-party action.
3. Open https://github.com/lucifers-0666/lucifers-0666/actions/workflows/metrics.yml and dispatch a new run on main. Re-running the old execution uses the old workflow revision.
4. The action replaces github-metrics.svg, which is already embedded in README.md. Until then, the local SVG explicitly indicates pending analytics.
5. If a new run fails, inspect the first failing step and its logs. Never paste a token into logs or chat.

The action is pinned to v3.34 commit 65836723097537a54cd8eb90f61839426b4266b6. The release is old; runtime compatibility is not yet verified. Weekly scheduling reduces automated maintenance commits. Public data may omit private work.

The profile palette is an original interpretation inspired by Starboy: cobalt #2855DD and crimson #E12438, not official album color codes. Technology logos are served by Skill Icons and Devicon; their availability depends on those services.
