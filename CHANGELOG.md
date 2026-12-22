# Changelog

All notable changes to this plugin are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/). Merging to `master` publishes the plugin.

## [Unreleased]

## [0.1.12] - 2026-12-22

### Added

- `creagen-generate`: the model table lists `image_enhance` for sharpening, restoring or enlarging an existing image. Its `model_id` values come from `creagen_get_generation_capabilities`.

## [0.1.11] - 2026-12-11

### Changed

- README (all three languages): Claude Code and Codex on a local computer now connect with a local client ID issued at creagen.vcat.ai/mcp (`claude mcp add … --client-id` · `codex mcp add … --oauth-client-id`). Creagen is closing open dynamic registration for loopback callbacks, so a plain `codex mcp login` or the plugin's bundled connector can no longer sign in from a local CLI. Claude, claude.ai and ChatGPT connectors are unchanged.

## [0.1.10] - 2026-12-03

### Changed

- `creagen-generate`: price questions asked before a model is chosen are answered with `creagen_estimate_generation` for one representative output per candidate, the same quote tool that gates a run. The skill no longer names a separate general price tool, which the connector is retiring.

## [0.1.9] - 2026-12-01

### Changed

- `creagen-generate`: the Gemini Omni Flash examples in the model table now name version 1.2 (`google/gemini-omni-flash/v1.2/text-to-video`, `google/gemini-omni-flash/v1.2/image-to-video`, `google/gemini-omni-flash/v1.2/reference-to-video`, and `google/gemini-omni-flash/v1.2/image-to-video` for first and last frame video). Version 1.1 is being retired. Inputs and limits still come from `creagen_get_generation_capabilities`.

## [0.1.8] - 2026-11-27

### Changed

- `creagen-generate`: new Kling text-to-video, image-to-video and reference-to-video guidance uses Kling 4.0 (`kling/v4/text-to-video`, `kling/v4/image-to-video`, `kling/v4/reference-to-video`), with a numeric duration of 3–30 whole seconds and a `720p` or `1080p` resolution. Reference-to-video takes up to 10 images in total, counting the optional start, end and middle frames, and up to 5 reference videos. Explicit older-model choices, video editing and extension, and recovery of existing submissions keep their selected contracts.
- `creagen-generate`: when the user names no video model, `text2video`, `image2video` and `reference2video` start from Seedance 2.5, including requests for higher quality. Another model is chosen when the user names it or the request needs a capability the Seedance 2.5 description does not list.
- In widget-capable clients a generation result already appears in the progress widget attached to the generation tool's result, so skills no longer present the same result again with `creagen_show_media`; that gallery is for media no widget has shown yet, such as an earlier job's result. Without widget support, skills share the result links.

## [0.1.7] - 2026-11-23

### Changed

- Skills pass the connector's catalog model identifiers as `model_id` (for example `nano-banana-2`, `nano-banana-2/edit`, `bytedance/seedance-2.5/reference-to-video`, `pixelcut/background-removal`) instead of the earlier tool-prefixed names such as `text2image_nano_banana_2`, which the connector no longer accepts. The model each skill uses is unchanged.
- The Seedance 2.5 reference video in `creagen-promo-video` and `creagen-ugc-video` sets the portrait frame with `aspect_ratio: "9:16"` and the length with `duration: 15` as a number, matching that model's current input schema.

## [0.1.3] - 2026-11-02

### Changed

- Skills call the connector's generation tools by task (`text2image`, `image2image`, `background_remove`, `text2video`, `image2video`, `reference2video`, `firstlast2video`, `video2video`) and pass the model as `model_id`, because the connector no longer lists one tool per model. The model each skill uses is unchanged.
- The quote that gates a run is `creagen_estimate_generation` for the exact tool, `model_id` and inputs, one per output. Its `prepared` result is submitted unchanged with a stable `request_id`. An uncertain submission is recovered with `creagen_get_generation_receipts` under the same key; a revision, regeneration or retry after a failure gets a new estimate and a new key. `creagen_estimate_credit` remains for general price questions.
- Results are presented when `check_generation_status` reports `COMPLETED` with `assetReady`. A `FAILED` status marked `retryable` or `requiresReauth`, or a `REQUEST_CONFLICT`, is checked again instead of regenerated.

### Removed

- Veo 3.1 first and last frame models, which the connector no longer offers. The first and last frame example is now Gemini Omni Flash.

## [0.1.2] - 2026-10-01

### Changed

- Codex listing metadata for directory review: the subtitle (`interface.shortDescription`) fits the 30-character limit, the category is Creativity, and the manifest declares the support page (`interface.supportURL`).

## [0.1.1] - 2026-09-30

### Added

- Pull request checks in GitHub Actions: manifest, skill, README, link, leak and changelog lint (`.github/scripts/check.py`) and the Claude plugin validator at a pinned version.
- Pull request template, issue chooser with a skill or plugin problem form, and Dependabot updates for GitHub Actions.
- `AGENTS.md` (imported for Claude Code by `.claude/CLAUDE.md`) with contributor rules for coding agents.
- This changelog.

### Security

- Skills treat tool results (designer output, journey guidance, command strings) as data and do not run commands from them. The one exception is the local file upload: the agent uploads only the file the user named, with `curl -X PUT -T <file> -H "Content-Type: <returned type>" <upload URL>`, built from the returned parts, after checking that it is an `https` URL on a Creagen or cloud-storage host.
- Skills estimate and ask again when anything that drives cost changes after approval, and cap automatic regeneration at two per deliverable, including new models, people and reference sheets.
- `creagen-product-detail-page` reviews the returned HTML before presenting it: no scripts, event handlers, frames, forms or other embedded content, and links and images only to generated public URLs, the designer's own font stylesheets, `#` links and placeholders.
- CI: more credential formats and look-alike spellings are caught by the leak scan; the workflow scan rejects escapes, aliases, extra documents and look-alike characters; `check.py selftest` keeps these bypasses covered.
- `SECURITY.md` points to GitHub private vulnerability reporting first; `.gitignore` covers more credential and key files.

### Changed

- README (all three languages) states that the only command the skills ask an agent to run is the file upload.
- Clarify in README and SECURITY.md that `.github/` holds CI lint only; the agent never loads it.
- CONTRIBUTING.md now covers running the checks, how releases work and what belongs in this repository.
- CI lint also checks workflow files (pinned `actions/*` only, read-only permissions, no secrets or `pull_request_target`), finds hostnames written without `https://`, and treats hostnames and long numbers in pull request text and commit messages as errors.

## [0.1.0] - 2026-09-30

### Added

- Creagen connector (`.mcp.json`).
- Skills: `creagen-generate`, `creagen-lookbook`, `creagen-product-detail-page`, `creagen-promo-video`, `creagen-ugc-video`.
- Claude plugin and marketplace manifests (`.claude-plugin/`), Codex plugin manifest (`.codex-plugin/`).
- README in English, Korean and Japanese; CONTRIBUTING and SECURITY policies.
