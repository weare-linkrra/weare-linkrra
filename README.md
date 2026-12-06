# Synap402 by Linkrra

Synap402 is an OpenAI-compatible inference API for open-weight language models, operated by Linkrra LLC. One endpoint (https://synap402.com/v1) serves models such as gpt-oss-20b, Qwen3 Coder 30B, DeepSeek V4 and GLM 5.3 with zero data retention: prompts and completions are not stored or used for training. Pay with prepaid credits from $5 by card, or per request in USDC through the x402 protocol. Live per-token prices are listed at https://synap402.com/models.

- Website: https://synap402.com
- Docs: https://synap402.com/docs
- Models and prices: https://synap402.com/models
- Company: Linkrra LLC, Wyoming, USA
- X: https://x.com/linkrra
- LinkedIn: https://www.linkedin.com/company/linkrra
- Contact: weare@linkrra.com

```bash
curl https://synap402.com/v1/chat/completions \
  -H "Authorization: Bearer $SYNAP402_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-oss-20b","messages":[{"role":"user","content":"Hello"}]}'
```
