# Profile telemetry setup

This profile integrates [lowlighter/metrics](https://github.com/lowlighter/metrics) at the verified v3.34 commit. The workflow runs Mondays at 06:00 IST or manually. No private repository access is required for the initial public-data configuration.

1. Create a classic personal access token with no additional scopes at https://github.com/settings/tokens/new. Set an expiration.
2. Store it as `METRICS_TOKEN` in https://github.com/lucifers-0666/lucifers-0666/settings/secrets/actions.
3. Run Profile telemetry from https://github.com/lucifers-0666/lucifers-0666/actions.
4. After a successful run, inspect `github-metrics.svg` for privacy and accuracy. Insert `![GitHub development analytics](./github-metrics.svg)` between the metrics markers in README.md.

Never commit the token. Do not grant broad private repository scopes. Generated SVGs are public. Metrics is third-party software; review its source and dependencies before granting access. The pinned release is old and API compatibility is not guaranteed. Language distribution is not a proficiency score. Scheduled image updates are automated maintenance, not human coding activity.

The custom crystal identity is a local SVG with no external scripts or fonts. GitHub sanitizes README HTML, so true CSS backdrop blur is not available; the visual uses SVG facets and metallic shading instead.
