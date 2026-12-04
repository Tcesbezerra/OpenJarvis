# Deploy an isolated OpenJarvis test service on Render

This Blueprint is intended only for development and integration testing of
Spinela with OpenJarvis. It deploys the OpenJarvis API adapter on Render Free
and sends inference requests to NVIDIA-hosted NIM at
`https://integrate.api.nvidia.com`.

**This is not a production deployment.** NVIDIA Developer Program access to
hosted NIM endpoints is for prototyping, research, development and testing.
NVIDIA states that serving real end users or conducting non-testing activity
is production use and requires an NVIDIA AI Enterprise license.

## Prerequisites

1. A Render account with access to the Free web-service plan.
2. An NVIDIA Developer Program account and an API key for a model with a
   currently available free endpoint in the NVIDIA API catalog.
3. Review the model's current rate limits, availability and usage terms in
   the NVIDIA API catalog before testing.

The Blueprint currently selects `openai/gpt-oss-20b`. If that endpoint is
unavailable to the account or has changed its model identifier, update
`--model` in `render.yaml` to the exact model ID shown in the catalog.

## Create the test service

1. In Render, create a **New Blueprint Instance** from this fork and select
   branch `spinela/nim-free-test-blueprint`.
2. When prompted, supply `NIM_API_KEY` as a secret. Do not commit this key
   to GitHub or place it in frontend code.
3. Review the planned resource. It should create a separate Free web service
   named `openjarvis-spinela-test`; it must not adopt or modify any existing
   Spinela service.
4. Apply the Blueprint only after reviewing the plan.
5. After deployment, retrieve the generated `OPENJARVIS_API_KEY` from the
   Render dashboard. Send it as `Authorization: Bearer <key>` to the
   OpenJarvis API.

The NIM engine uses the NVIDIA-hosted endpoint by default. It supports
`NIM_HOST` as an optional override and reads `NIM_API_KEY` for bearer
authentication. The Render service itself is separately protected by the
generated `OPENJARVIS_API_KEY`.

## Important limitations

- NVIDIA Developer Program hosted NIM access is for development, research
  and evaluation, not production use with real end users.
- Render Free services spin down when idle and may have cold-start latency.
- The Render Free filesystem is ephemeral and no persistent disk is configured. Files under
  `/home/openjarvis/.openjarvis`, including local databases, caches,
  connector tokens and learned state, can be lost on restart, spin-down or
  redeploy.
- Do not store Spinela's durable memory in OpenJarvis. Keep the existing
  Spinela PostgreSQL memory as the source of truth.
- Do not send personal or sensitive user data to this test service.
- Do not connect this test service to the production PWA or backend.

## Test boundary

Validate only health, authenticated API access, a synthetic prompt, response
format and provider error handling. Use synthetic data and a non-production
test client. A successful `/health` response does not prove inference works;
run a separate authenticated chat-completion test.

The production Spinela backend, database, credentials, PWA and existing Render
services must remain unchanged throughout this test.
