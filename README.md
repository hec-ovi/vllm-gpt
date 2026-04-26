<h1 align="center">vllm-gpt</h1>

<p align="center">
  <strong>Production-oriented local inference baseline for <code>openai/gpt-oss-20b</code> on AMD Strix Halo. OpenAI Responses API over a verified ROCm/vLLM image, no source build.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Working-brightgreen" alt="Status" />
  <img src="https://img.shields.io/badge/AMD-Strix_Halo-ED1C24?logo=amd&logoColor=white" alt="AMD Strix Halo" />
  <img src="https://img.shields.io/badge/ROCm-7.2-EF5B25?logo=amd&logoColor=white" alt="ROCm" />
  <img src="https://img.shields.io/badge/vLLM-0.14.0rc0-4B2E83" alt="vLLM" />
  <img src="https://img.shields.io/badge/GPT--OSS-20B-111111" alt="GPT-OSS" />
  <img src="https://img.shields.io/badge/License-MIT-blue" alt="License" />
</p>

---

## What this is

A single Docker Compose service that runs `openai/gpt-oss-20b` behind OpenAI-style `/v1/responses` on AMD Strix Halo, using a host-mounted weights cache and a prebuilt ROCm/vLLM image (`rocm/vllm-dev:rocm7.2_navi_ubuntu24.04_py3.12_pytorch_2.9_vllm_0.14.0rc0`). No local build, no patches.

This repository exists because getting GPT-OSS, vLLM, ROCm, and Strix Halo to agree with each other was not a one-command story. Stock paths failed, ROCm lanes differed, memory behavior needed manual control, and several Responses edge cases only became visible after real end-to-end testing. The result here is the smallest setup that still feels close to a production-grade home inference system: one service, one model, one mounted cache, one documented set of caveats, and no unnecessary abstraction.

Tested on:

- AMD Strix Halo / `gfx1151`
- Ubuntu `25.10`
- local host-mounted GPT-OSS cache
- OpenAI-style `/v1/responses` clients

## Stack

- 🔴 ROCm image lane: `rocm/vllm-dev:rocm7.2_navi_ubuntu24.04_py3.12_pytorch_2.9_vllm_0.14.0rc0`
- 🟠 Hardware target: AMD Strix Halo / `gfx1151`
- 🟢 Runtime: vLLM serving GPT-OSS over `/v1/responses`
- 🔵 API shape: OpenAI-style Responses API
- ⚪ Deployment: Docker Compose only, host-backed weights

## Why This Shape

This repo is intentionally narrow because narrow is what survived contact with the hardware:

- a prebuilt AMD ROCm image instead of another failing source-build path
- a single model instead of a multi-profile matrix
- hard-capped KV cache instead of vague auto-reservation
- Compose-only deployment instead of a broad backend stack before inference was even stable

If you want the closest thing to a production-ready home Strix Halo GPT-OSS serve layer, this is the right baseline to start from.

## Project Structure

```text
.
├── .env.template
├── .gitignore
├── README.md
├── llm.txt
└── docker-compose.yml
```

This repo is intentionally Docker Compose only. There is no `Dockerfile` because the working path here is a prebuilt image, not a local build.

## Quick Start

```bash
cp .env.template .env
# edit .env and set VLLM_HOST_MODELS_DIR to your host cache directory
docker compose up -d
```

### Verify

```bash
curl http://127.0.0.1:8000/health
curl http://127.0.0.1:8000/v1/models
curl http://127.0.0.1:8000/v1/responses \
  -H "Content-Type: application/json" \
  -d '{"model":"openai/gpt-oss-20b","input":"Reply with exactly: ready"}'
```

First boot is not instant. On the tested Strix Halo rig, weights, KV cache, and warmup took a couple of minutes before the API became ready.

## Verified Behavior

- `gpt-oss-20b` booted successfully on Strix Halo with the mounted local cache
- `/health` and `/v1/models` returned correctly
- `/v1/responses` returned normal assistant messages
- Function tools worked with `tool_choice: "auto"`
- `function_call_output` follow-up requests worked
- SSE streamed tool-call argument deltas
- The service stayed healthy through repeated inference, tool-calling, and long-context stress tests

With the conservative profile in `.env.template`, vLLM reported:

- model load: `14.2905 GiB`
- KV cache: `4.00 GiB`
- total explicit device-side budget: about `18.29 GiB`

## Known Limitations

- `tool_choice: "required"` is rejected on this GPT-OSS Harmony Responses path. Use `tool_choice: "auto"` only.
- Raw reasoning is exposed in Responses output on this image. If `max_output_tokens` is too low, the reasoning tokens can consume the entire budget and the final assistant message may be missing even though the request returns `200`.
- vLLM response-store memory is not production-safe. If enabled, it is in-memory only, lost on restart, and upstream warns that it leaks because entries are never evicted.
- Long-context behavior near the ceiling is not fully reliable on this image. We observed clean `400` rejections when over limit, but also inconsistent behavior on very large prompts: around `90k` tokens streaming started correctly, while near the `131072` cap some requests stalled or timed out client-side.
- `reasoning.effort="minimal"` / `"none"` were not reliable in this image during testing.

## Documentation

The most accurate API documentation for this repo is the official vLLM server documentation, because this project exposes raw `vllm serve` rather than a custom backend.

Primary references:

- vLLM OpenAI-compatible server docs:
  - https://docs.vllm.ai/en/stable/serving/openai_compatible_server.html
- vLLM `v0.14.0` server docs, closer to this image family:
  - https://docs.vllm.ai/en/v0.14.0/serving/openai_compatible_server/

Relevant OpenAI references for request/response semantics:

- Responses API:
  - https://platform.openai.com/docs/api-reference/responses
- Function calling:
  - https://platform.openai.com/docs/guides/function-calling
- Reasoning:
  - https://platform.openai.com/docs/guides/reasoning

When the container is running, the live FastAPI docs are typically available at:

- `http://127.0.0.1:8000/docs`
- `http://127.0.0.1:8000/openapi.json`

This repository only claims the subset we actually validated:

- `/health`
- `/v1/models`
- `/v1/responses`

## Tool Calling Notes

The working flow is native Responses-style tool calling:

1. Send `input` plus `tools`
2. Receive a structured `function_call` item
3. Execute the tool in your backend
4. Send `function_call_output`
5. Receive the final assistant message

For a production architecture, the clean split is:

- let vLLM own inference, decoding, and tool-call generation
- let your backend own tool execution, persistence, retries, timeouts, and policy

## Memory Notes

Use the built-in vLLM store only if you explicitly want `previous_response_id` / background cancel. For real production memory, keep session state in your own backend or database layer.

## Why The Config Looks Conservative

Strix Halo is UMA. If you let vLLM auto-size KV cache aggressively, it can reserve a huge portion of shared memory. This repo hard-caps KV cache at `4 GiB` to keep the footprint sane for single-session local use.

## Read More

See `llm.txt` for the line-by-line `.env.template` explanation, the tested request/response shapes, and the exact caveats we observed.

---

## License

[MIT](LICENSE).
