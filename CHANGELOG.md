# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.3.0, 2026-12-22

- Added the FLUX 3 video upscale v2 endpoint, `POST /v1/flux-tools/video-upscale-v2`: `Client.GenerateFluxToolsVideoUpscaleV2V1FluxToolsVideoUpscaleV2Post` and `Client.GenerateFluxToolsVideoUpscaleV2V1FluxToolsVideoUpscaleV2PostWithBody`, plus `ClientWithResponses.GenerateFluxToolsVideoUpscaleV2V1FluxToolsVideoUpscaleV2PostWithResponse` and `ClientWithResponses.GenerateFluxToolsVideoUpscaleV2V1FluxToolsVideoUpscaleV2PostWithBodyWithResponse`.
- Added the request builders `NewGenerateFluxToolsVideoUpscaleV2V1FluxToolsVideoUpscaleV2PostRequest` and `NewGenerateFluxToolsVideoUpscaleV2V1FluxToolsVideoUpscaleV2PostRequestWithBody`, the parser `ParseGenerateFluxToolsVideoUpscaleV2V1FluxToolsVideoUpscaleV2PostResponse`, and the types `GenerateFluxToolsVideoUpscaleV2V1FluxToolsVideoUpscaleV2PostResponse`, `GenerateFluxToolsVideoUpscaleV2V1FluxToolsVideoUpscaleV2PostJSONRequestBody` (an alias of `Flux3VideoUpscaleInputs`) and `GenerateFluxToolsVideoUpscaleV2V1FluxToolsVideoUpscaleV2Post200JSONResponseBody`.
- `ClientInterface` and `ClientWithResponsesInterface` gained the four new methods. Code that implements these interfaces, such as a mock, must add them.
- Updated the doc comments on the existing video upscale method and on `Flux3VideoUpscaleInputs`. `UpscaleFactor` now accepts 1 to 5 in creative mode and 1 to 3 in precise mode. The output keeps the clip's frame rate up to 30 fps, and clips up to 60 seconds are accepted. `Prompt` should describe the scene in full sentences, because creative mode skips short phrases and anything about sound.

## v0.2.2, 2026-12-11

- Raised the minimum Go version in `go.mod` from 1.26.11 to 1.26.12. Go 1.26.12 fixes three standard library vulnerabilities reported by `govulncheck` (GO-2026-7049, GO-2026-7051 and GO-2026-7052).
- Updated `Dockerfile.dev` to the `golang:1.26.12-trixie` base image and its new digest.
- Updated the Go version in the setup reference of the `go-bfl` skill.
- No exported API changes.

## v0.2.1, 2026-12-10

- Updated the `Result` field doc comment on `ResultResponse` and `SettledCostResultResponse`. Successful media results with `sample` or `samples` include `upsampled_prompt`, a string or null, except Cards. Polling and completion webhooks use the same prompt contract. Cards v1 and v2 keep their JSON string in `prompt` without `upsampled_prompt`.
- No exported API changes. Only generated doc comments and field alignment changed.

## v0.2.0, 2026-12-09

- Added the FLUX.3.1 video endpoint: `Client.Flux31VideoV1Flux31VideoPost` and `Client.Flux31VideoV1Flux31VideoPostWithBody`, plus `ClientWithResponses.Flux31VideoV1Flux31VideoPostWithResponse` and `ClientWithResponses.Flux31VideoV1Flux31VideoPostWithBodyWithResponse`.
- Added the request builders `NewFlux31VideoV1Flux31VideoPostRequest` and `NewFlux31VideoV1Flux31VideoPostRequestWithBody`, the parser `ParseFlux31VideoV1Flux31VideoPostResponse`, and the types `Flux31VideoV1Flux31VideoPostResponse`, `Flux31VideoV1Flux31VideoPostJSONRequestBody` and `Flux31VideoV1Flux31VideoPost200JSONResponseBody`.
- Added the request type `Flux31VideoInputs` and the reference type `Flux31VideoReference`. `Flux31VideoInputs` takes a prompt, `AspectRatio`, `Duration`, `Mode`, `Resolution`, `References` and `Version`. It covers text to video, image to video with a start frame, and reference to video. `References` cannot be sent together with a start frame.
- Added the enums `Flux31VideoInputsAspectRatio0`, `Flux31VideoInputsMode`, `Flux31VideoInputsResolution`, `Flux31VideoInputsVersion` and `Flux31VideoReferenceType`, each with constants and a `Valid` method. Added the union types `Flux31VideoInputs_AspectRatio` and `Flux31VideoInputs_Duration`, which also accept `auto`.
- `ClientInterface` and `ClientWithResponsesInterface` gained the four new methods. Code that implements these interfaces, such as a mock, must add them.

## v0.1.7, 2026-12-05

- Updated the `SafetyTolerance` field comments on the request types, for example `Flux2Inputs`, `Flux2FlexInputs`, `Flux2KleinInputs`, `Flux31ImageInputs` and `FinetuneFluxUltraInput`. The range is now 0 to 6, with 0 the strictest. Without an approved organization moderation policy the maximum is 4, 5 or 6 depending on the model.
- The old comments gave a range of 0 to 7 and said unapproved levels return 422.
- No exported API changes. Only generated doc comments changed.

## v0.1.6, 2026-12-04

- Added the FLUX.3.1 image endpoint: `Client.Flux31ImageV1Flux31ImagePost` and `Client.Flux31ImageV1Flux31ImagePostWithBody`, plus `ClientWithResponses.Flux31ImageV1Flux31ImagePostWithResponse` and `ClientWithResponses.Flux31ImageV1Flux31ImagePostWithBodyWithResponse`.
- Added the request builders `NewFlux31ImageV1Flux31ImagePostRequest` and `NewFlux31ImageV1Flux31ImagePostRequestWithBody`, the parser `ParseFlux31ImageV1Flux31ImagePostResponse`, and the types `Flux31ImageV1Flux31ImagePostResponse`, `Flux31ImageV1Flux31ImagePostJSONRequestBody` and `Flux31ImageV1Flux31ImagePost200JSONResponseBody`.
- Added the request type `Flux31ImageInputs` and `Flux31BoundingBox`. `Flux31ImageInputs` has `Prompt`, `Images`, `Mask`, `AspectRatio`, `Resolution`, `Width`, `Height`, `Mode`, `Grounding`, `BoundingBoxes`, `OutputFormat`, `SafetyTolerance`, `User`, `Version` and webhook fields.
- Added the enums `Flux31ImageInputsAspectRatio`, `Flux31ImageInputsGrounding`, `Flux31ImageInputsMode`, `Flux31ImageInputsOutputFormat`, `Flux31ImageInputsResolution` and `Flux31ImageInputsVersion`, each with constants and a `Valid` method.
- Added the union type `Flux31ImageInputs_Images`, which holds one image or a list of images.
- `ClientInterface` and `ClientWithResponsesInterface` gained the four new methods. Code that implements these interfaces, such as a mock, must add them.

## v0.1.5, 2026-11-20

- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11. Go 1.26.10 has GO-2026-6859, a `net/http` crash from a `MaxBytesReader` header race, which `govulncheck` reports.
- Moved the development image (`Dockerfile.dev`) to `golang:1.26.11-trixie` with its digest pinned.
- Updated the Go version in the setup reference of the `go-bfl` skill.
- No exported API changes.

## v0.1.4, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.3, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.1.2, 2026-10-22

- Added `Flux3ImageInputs.Width` and `Flux3ImageInputs.Height` for exact output size in pixels. Set both together; they override `Resolution`.
- Added the `Flux3ImageInputsResolutionMatchInput` constant (`"match_input"`) for `Flux3ImageInputs.Resolution`. It applies to edits only and keeps the size of the first reference image. `Valid()` accepts it.
- Added an optional `User` field, an opaque end user identifier, to `Flux3ImageInputs`, `Flux3ImageKleinInputs` and `FinetuneFluxUltraInput`.
- Updated the `Flux3ImageInputs.Resolution` doc comment: `1k` is the default.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck. The dev image and the skill setup notes use 1.26.10 too.
- Updated the `ca-certificates` pin in `Dockerfile.dev` to `20261020-r0`.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.0, 2026-10-17

- Added `bfl`, a REST client generated with oapi-codegen from Black Forest Labs' BFL API spec version 0.0.1 (OpenAPI 3.1.0), downloaded from https://api.bfl.ai/openapi.json. Covers all 30 operations for image and video generation, image and video tools, fine-tune management, credits and result polling.
- Added OpenAPI 3.0 conversion for nullable unions, constants and keyframe tuples, request and response tests, a submit-then-poll example, development tooling and the `go-bfl` agent skill.
