# Claude Compatible Settings

This repository contains working `settings.json` configurations for connecting Claude-based tools to alternative AI providers using the Anthropic-compatible API.

Supported providers:

- Alibaba Cloud DashScope
- Ollama Cloud
- OpenRouter
- Local gateways
- Other Anthropic-compatible endpoints

⚠️ **Never commit real API keys.** Use environment variables instead.

---

## Quick Start

1. Copy `settings.json` as your starting template
2. Choose a provider config from `providers/`
3. Replace `${ENV_VAR}` placeholders with actual keys or env vars
4. Save as your `settings.json`

## File Structure

```
claude-compatible-settings/
├── README.md                    # This file
├── settings.json                # Main template (start here)
└── providers/
    ├── alibabacloud.json        # Alibaba Cloud DashScope
    ├── ollama.json              # Ollama Cloud
    ├── openrouter.json          # OpenRouter aggregation
    └── local-gateway.json       # Self-hosted gateway
```

## Template Format

```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "${YOUR_API_KEY}",
    "ANTHROPIC_BASE_URL": "https://provider-api-endpoint.com",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "model-small",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "model-medium",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "model-large"
  },
  "model": "opus",
  "effortLevel": "high"
}
```

## Security Best Practices

- Use `${ENV_VAR}` syntax for keys
- Never commit `.env` files
- Use `settings.json.template` for version control
- Keep real `settings.json` in `.gitignore`

## Resources

- [Claude API Documentation](https://docs.anthropic.com/)
- [Ollama Documentation](https://ollama.ai/docs)
- [OpenRouter Documentation](https://openrouter.ai/docs)

---

**Maintained by:** [rejaulalomkhan](https://github.com/rejaulalomkhan)
