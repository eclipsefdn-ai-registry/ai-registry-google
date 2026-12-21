# AI Registry — Google (Inferred)

> **Inferred vendor repository.** This repo is maintained by the [AI Registry](https://github.com/eclipsefdn-ai-registry/ai-registry-core) project, not by Google. It pre-seeds the registry with Agent Skills, Plugins and a plugin marketplace published by Google on GitHub, and with MCP servers Google operates or publishes, taken from the official MCP registry or from Google's own documentation.
>
> *This entry is based solely on information published through Google's official public channels. Google has not endorsed, approved or validated this listing, and is not necessarily participating in the AI Registry.*

## Sources

Approvals come from repositories in the GitHub-verified [`google`](https://github.com/google) organization and in the [`googleworkspace`](https://github.com/googleworkspace), [`googleapis`](https://github.com/googleapis), [`googlemaps`](https://github.com/googlemaps) and [`gemini-cli-extensions`](https://github.com/gemini-cli-extensions) organizations named below, from Google's MCP catalog at [docs.cloud.google.com/mcp/supported-products](https://docs.cloud.google.com/mcp/supported-products), and from the MCP registry's Google namespaces (`com.googleapis.*`, `io.github.google`, `goog.*`).

The [`firebase`](https://github.com/firebase) organization is admitted as a Google source for future audits. It is not GitHub-verified, so it was admitted on two signals instead: Firebase is a Google product whose documentation lives on Google's product domain `firebase.google.com` (where the organization's blog link points), and each artifact taken from it must itself be documented on `firebase.google.com`. The organization's name alone is not enough. Nothing from it is approved yet; the next audit researches `io.github.firebase/firebase-mcp` and `firebase/agent-skills`.

## What this repo contains

### Agent Skills

- [google/skills](https://github.com/google/skills), Google's official Agent Skills repository: everything under `skills/ads/*`, `skills/analytics/*`, `skills/cloud/*`, `skills/developers/*` and `skills/identity/*`, plus `skills/platform-devices/litert-google-tensor`. The globs pick up newly published skills on the next consolidation.
- [googleworkspace/cli](https://github.com/googleworkspace/cli): all skills under `skills/*`, the Google Workspace CLI's bundled skills for Gmail, Drive, Docs, Sheets, Calendar, Chat and more.
- Customer-facing skills from individual repositories in the `google` organization, each scoped to the skill folders that were read and work installed on their own: [adk-python](https://github.com/google/adk-python) (`bigquery-ai-ml`, `bigquery-graph`), [agentmesh](https://github.com/google/agentmesh), [android-cuttlefish](https://github.com/google/android-cuttlefish) (`podcvd`), [anneal](https://github.com/google/anneal) (`cargo-anneal`, `spec-authoring`, `proof-scaling`, `boundary-audit`), [dart-neats](https://github.com/google/dart-neats) (`re2c-scanners`), [doubleml-pipeline](https://github.com/google/doubleml-pipeline) (`causal-insights`), [langextract](https://github.com/google/langextract), [mantis](https://github.com/google/mantis) (15 of its skills), [mcp-security](https://github.com/google/mcp-security) (the Google SecOps skills), [merchant-api-samples](https://github.com/google/merchant-api-samples) (`mapi-developer-assistant`), [meridian](https://github.com/google/meridian) (`skills/*`), [meridian-geox](https://github.com/google/meridian-geox) (six skills), [rust-skills](https://github.com/google/rust-skills) (`unsafe_rust_review`), [safer_cffi](https://github.com/google/safer_cffi), [sedpack](https://github.com/google/sedpack), [skills_lint.dart](https://github.com/google/skills_lint.dart) (`skills-lint-setup`, `skills-lint-validation`), [synthetic-respondent-eval](https://github.com/google/synthetic-respondent-eval), [three-live](https://github.com/google/three-live) (`three-live-authoring`), [torq](https://github.com/google/torq), [xrblocks](https://github.com/google/xrblocks) (`xb-anchors`, `xb-debug-app`) and [zerocopy](https://github.com/google/zerocopy) (`unsafe-rust`).

### Plugins and marketplace

- **`google-plugins` marketplace**: the Codex marketplace file in [google/skills](https://github.com/google/skills). Every plugin it lists becomes a plugin approval at consolidation, and the file is re-read on every run. Most entries point at `GoogleCloudPlatform/*` plugin repositories pinned to a release tag.
- [google/agents-cli](https://github.com/google/agents-cli) (`io.github.google/agents-cli`).
- [gemini-cli-extensions/bigquery-data-analytics](https://github.com/gemini-cli-extensions/bigquery-data-analytics) (`io.github.gemini-cli-extensions/bigquery-data-analytics`), a plugin bundling BigQuery-focused Agent Skills.

### MCP servers

- **Google-managed remote servers**: 90 at the time of writing (2026-12-21), each a row of Google's MCP catalog at [docs.cloud.google.com/mcp/supported-products](https://docs.cloud.google.com/mcp/supported-products) with one fixed `googleapis.com` endpoint (Google Cloud, Google Workspace, Google Home, Maps, Merchant API, Pay and Wallet, Health). Fifteen are listed in the MCP registry under Google's own `com.googleapis.<service>/mcp` namespace and use those IDs. The rest are not in the registry, so they are `selfPublished` under `com.googleapis/<product>` IDs, with `metadata` and a `config` taken from the catalog. Where Google labels a server Preview, Developer Preview, Early Access or experimental, its description says so, since the schema has no maturity field. Each endpoint answered an MCP initialize handshake when it was approved.
- [**MCP Toolbox for Databases**](https://github.com/googleapis/mcp-toolbox) (`io.github.googleapis/mcp-toolbox`): registry-listed, with a self-published generic config (`npx @toolbox-sdk/server --stdio --prebuilt=<database>`) since the registry only lists the OCI image.
- [**Google Maps Platform Code Assist**](https://github.com/googlemaps/platform-ai) (`io.github.googlemaps/platform-ai`): self-published with Google's hosted endpoint `https://mapscodeassist.googleapis.com/mcp`, taken from the repository's README.
- [**Google Workspace Developer Tools**](https://github.com/googleworkspace/developer-tools) (`goog.workspace-developer/developer-tools`): registry-listed under Google's `.goog` namespace, with its hosted endpoint `https://workspace-developer.goog/mcp`.
- **clasp MCP server** (`io.github.google/clasp-mcp`): the stdio server bundled in Google's `@google/clasp` CLI, self-published.
- **`io.github.google/aetherux`, `io.github.google/agentmesh` and `io.github.google/three-live`**: registry-listed under the `io.github.google` namespace, each with its `server.json` in the matching `google` repository.

## Considered and excluded

- **`firebase` organization**: admitted as a source (see [Sources](#sources)), but nothing from it is approved yet.
- **MCP catalog rows without one connectable endpoint**: Gemini Enterprise Agent Platform and Secure Source Manager publish per-toolset and per-region URLs only. Managed Service for Apache Airflow's regional endpoints are covered by the registry-listed `com.googleapis.composer/mcp`. Policy Analyzer shares Cloud Asset Inventory's endpoint, and the catalog's Maps Code Assist row shares `io.github.googlemaps/platform-ai`'s.
- **Third-party MCP registry entries for Google servers**: an unrelated account registered Maps Platform Code Assist under its own GitHub identity; this repo does not use that entry.
- **Contributor and repository-bound skills**: skills that describe working on their own repository, or that read files outside their folder, are left out. These include `adk-python`'s `.agents/skills/*`, `zerocopy-review` and `zerocopy-development`, `unsafe_rust_review_experimental`, `skills_lint.dart`'s `.agents/skills`, `three-live`'s `xr-live-plugin-dev`, Anneal's `change-review`, `source-control`, `trust-review` and `report-upstream`, four `mantis` skills bound to the repository's `schema.json` plus `mantis-launch` and `mantis-configure`, and six `xrblocks` skills (`xb-contribute-sdk`, and five that read `../../docs`, `../../src` or `../../templates`).

## Known issues

- Seven `google-plugins` marketplace entries (`alloydb`, `bigtable`, `cloud-sql-mysql`, `cloud-sql-postgresql`, `cloud-sql-sqlserver`, `dataproc` and `firestore-native`) are pinned to tags older than the `plugin.json` in their repositories, so they publish no plugin entry until Google moves them to a newer tag.

## Documentation

See the [Vendor Guide](https://github.com/eclipsefdn-ai-registry/ai-registry-core#vendor-guide) in the central repository for how vendor repos work, how to add approvals, and how validation runs.
