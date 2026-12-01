## HumanShot GEO Probe

Send a prompt and select South Korea, Japan or the United States. HumanShot runs ChatGPT web search from the selected region and returns the answer with source links when they are available. To compare regions, send the same prompt in a separate request for each region.

## API and payment

`POST https://humanshot.dev/v1/chat` takes a JSON body with a `region` and `prompt`. The public x402 path costs 0.06 USDC per request on Solana mainnet. An unsigned request receives HTTP 402 with the payment requirements. An agent with a compatible wallet can pay and retry through x402 without a HumanShot account or API key.

- [OpenAPI and request examples](https://humanshot.dev/openapi.json)
- [x402 payment and discovery manifest](https://humanshot.dev/.well-known/x402.json)
- [Agent-facing documentation](https://humanshot.dev/llms.txt)
