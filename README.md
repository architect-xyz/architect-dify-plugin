# Architect Inference plugin for Dify

[Architect Inference](https://architect.co/inference/) is an auction exchange for LLM inference, from [Architect](https://architect.co). Providers post standing offers. The exchange ranks the eligible offers for each request, sets a price cap before the first token, and charges for the tokens used.

This plugin adds Architect Inference as a model provider in [Dify](https://dify.ai). It is on the [Dify Marketplace](https://marketplace.dify.ai/plugins/architect-xyz/liquid). The guide is [Dify plugin](https://architect.co/inference/docs/plugin-dify).

## Setup

1. Create a workspace on [Architect Inference](https://inference.ai.exchange), add a balance, and create a `spend` key. See [API keys](https://architect.co/inference/docs/keys).
2. In Dify, open **Settings > Model Provider** and install **Architect Inference**.
3. Paste the key in **API Key**. Leave **API Base URL** empty to use `https://router.inference.ai.exchange/v1`.

## Models

`liquid.auto` is in the list. It lets the exchange choose the model for each request.

To use another model, choose **Add Model** and enter its name exactly as `GET /v1/models` returns it. Set the context size and the features of that model.

## Cost

The exchange sets a cap on each request. It sends the cap in the `x-liquid-cap-usd` response header. To limit total spend, set a spending limit on the key.

## Payments

The plugin makes no payments and moves no funds. It sends chat requests only. Architect Inference charges the balance of your workspace, which you manage on the Architect Inference site.

## Links

- [Architect Inference](https://architect.co/inference/): the exchange.
- [Documentation](https://architect.co/inference/docs): guides for each app and API.
- [Models](https://architect.co/inference/models): the models on the exchange and their prices.
- [Source](https://github.com/architect-xyz/liquid-dify-plugin): this repository.

Other open-source tools for Architect Inference:

| Repository | What it is |
| --- | --- |
| [arc-cli](https://github.com/architect-xyz/arc-cli) | The `arc` command. It runs a coding agent on the exchange. |
| [liquid-inference-guide](https://github.com/architect-xyz/liquid-inference-guide) | Setup guides, agent skills and reference provider code. |
| [ai-sdk-provider](https://github.com/architect-xyz/ai-sdk-provider) | The provider for the Vercel AI SDK. |
| [openclaw-liquid-inference](https://github.com/architect-xyz/openclaw-liquid-inference) | The plugin for OpenClaw. |
| [hermes-liquid-inference](https://github.com/architect-xyz/hermes-liquid-inference) | The plugin for Hermes Agent. |
| [liquid-dsh-plugin](https://github.com/architect-xyz/liquid-dsh-plugin) | The plugin for DeepSeek Harness. |
| [comfyui-liquid-inference](https://github.com/architect-xyz/comfyui-liquid-inference) | The image and video nodes for ComfyUI. |
