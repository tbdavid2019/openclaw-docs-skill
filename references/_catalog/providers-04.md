# Providers documentation catalog

Model provider authentication and configuration.

Open only the entries relevant to the current request. Start with at most three documents.

- [Rerank (Decision models)](../providers/rerank.md) — Use any /rerank endpoint (vLLM, TEI, Infinity, Cohere, Jina, Voyage) as a Decision model. Read when: You already run a reranker and want to use it as a Decision model; You want a local, keyless Decision model for the Knowledge recall gate.
- [Runway](../providers/runway.md) — Runway video generation setup in OpenClaw. Read when: You want to use Runway video generation in OpenClaw; You need the Runway API key/env setup; You want to make Runway the default video provider.
- [SenseAudio](../providers/senseaudio.md) — SenseAudio batch speech-to-text for inbound voice notes. Read when: You want SenseAudio speech-to-text for audio attachments; You need the SenseAudio API key env var or audio config path.
- [SGLang](../providers/sglang.md) — Run OpenClaw with SGLang (OpenAI-compatible self-hosted server). Read when: You want to run OpenClaw against a local SGLang server; You want OpenAI-compatible /v1 endpoints with your own models.
- [StepFun](../providers/stepfun.md) — Use StepFun models with OpenClaw. Read when: You want StepFun models in OpenClaw; You need StepFun setup guidance.
- [Synthetic](../providers/synthetic.md) — Use Synthetic's Anthropic-compatible API in OpenClaw. Read when: You want to use Synthetic as a model provider; You need a Synthetic API key or base URL setup.
- [Telnyx](../providers/telnyx.md) — Telnyx setup for OpenAI-compatible AI inference. Read when: You want to run Telnyx-hosted models in OpenClaw; You want one OpenAI-compatible API for Telnyx AI inference.
- [Tencent Cloud (TokenHub / TokenPlan)](../providers/tencent.md) — Tencent Cloud TokenHub and TokenPlan setup for hy4-preview. Read when: You want to use Tencent hy4-preview with OpenClaw; You need the TokenHub or TokenPlan API key setup.
- [Together AI](../providers/together.md) — Together AI setup (auth + model selection). Read when: You want to use Together AI with OpenClaw; You need the API key env var or CLI auth choice.
- [Venice AI](../providers/venice.md) — Use Venice AI privacy-focused models in OpenClaw. Read when: You want privacy-focused inference in OpenClaw; You want Venice AI setup guidance.
- [Vercel AI gateway](../providers/vercel-ai-gateway.md) — Vercel AI Gateway setup (auth + model selection). Read when: You want to use Vercel AI Gateway with OpenClaw; You need the API key env var or CLI auth choice.
- [vLLM](../providers/vllm.md) — Run OpenClaw with vLLM (OpenAI-compatible local server). Read when: You want to run OpenClaw against a local vLLM server; You want OpenAI-compatible /v1 endpoints with your own models.
- [Volcengine (Doubao)](../providers/volcengine.md) — Volcano Engine setup (Doubao models, coding endpoints, and Seed Speech TTS). Read when: You want to use Volcano Engine or Doubao models with OpenClaw; You need the Volcengine API key setup; You want to use Volcengine Speech text-to-speech.
- [Vydra](../providers/vydra.md) — Use Vydra image, video, and speech in OpenClaw. Read when: You want Vydra media generation in OpenClaw; You need Vydra API key setup guidance.
- [xAI](../providers/xai.md) — Use xAI Grok models in OpenClaw. Read when: You want to use Grok models in OpenClaw; You are configuring xAI auth or model ids.
- [Xiaomi MiMo](../providers/xiaomi.md) — Use Xiaomi MiMo pay-as-you-go and Token Plan models with OpenClaw. Read when: You want Xiaomi MiMo models in OpenClaw; You need Xiaomi MiMo auth or Token Plan setup.
- [Z.AI](../providers/zai.md) — Use Z.AI (GLM models) with OpenClaw. Read when: You want Z.AI / GLM models in OpenClaw; You need a simple ZAI_API_KEY setup.
