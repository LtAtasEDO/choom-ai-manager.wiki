# Provider, Context & Thinking

## Local vs Cloud
Chooom AI Manager supports local LLM and Cloud inference. However, for sake of data privacy; it is recommended to use a local LLM provider like LM Studio or llama server, KoboldCpp or local Unsloth APIs. Remember, Unsloth Remote Cloudflare tunnels send data through a cloud. If privacy matters to you and your table, always use a local LLM provider first.

## Model ID
- Model ID is based on your LLM server API hook
- API Endpoint URL has some examples, verify with your selected provider but it should end with `/v1/chat/completions`

## Context
- Context Window Budget, designing something that is universal on a Foundry module that is lightweight seemed problematic. So without scope float, a simple model with a quantization was chosen as a baseline. The context and turns will vary based on which model and quantization you choose and which hardware you have available to run with. In the end you have the hardware and power to set this up on your chosen LLM server, use your best judgement here.

## Thinking Token Headroom
- Thinking/Reasoning Token Headroom, if you have a thinking model, adjust this on your server side to match your thinking headroom too. Some models have a higher thinking headroom out the gate or lower. Or turn thinking off, your choice. Some models RP better with no thinking, others need some thinking.

## API Key
- It is recommended you set this up before you start session, don't share this with anyone. If your selected LLM service allows you to create an inference only token with no tool calls, that is recommended. Unsloth allows that.