# Claude-Compatible Settings

This repository contains configuration files and templates for setting up Claude-compatible AI providers in various gateway and IDE environments.

## 📁 Structure

```
claude-compatible-settings/
├── README.md                    # This file
├── providers/                   # Provider-specific configurations
│   ├── alibabacloud.json        # Alibaba Cloud (Qwen) setup
│   ├── ollama.json              # Local Ollama server setup
│   ├── openrouter.json          # OpenRouter aggregation service
│   └── local-gateway.json       # Local gateway (OpenClaw, etc.)
│
└── examples/                    # Example configurations
    └── settings-template.json   # Starting template for new setups
```

## 🚀 Quick Start

1. Choose your provider from the `providers/` directory
2. Copy the relevant JSON configuration
3. Adjust API keys, endpoints, and model names to match your setup
4. Paste into your IDE or gateway settings

## 📋 Providers

| Provider | File | Use Case |
|----------|------|----------|
| **Alibaba Cloud** | `providers/alibabacloud.json` | Qwen models (qwen-max, qwen-plus) |
| **Ollama** | `providers/ollama.json` | Local/private LLM hosting |
| **OpenRouter** | `providers/openrouter.json` | Access 100+ models via one API |
| **Local Gateway** | `providers/local-gateway.json` | OpenClaw, LiteLLM, etc. |

## 📝 Template

See [`examples/settings-template.json`](examples/settings-template.json) for a blank template with all available fields.

## 🔒 Security Notes

- Never commit real API keys to this repository
- Use environment variables or `.env` files for secrets
- Rotate keys regularly

## 📖 Resources

- [Claude API Documentation](https://docs.anthropic.com/)
- [OpenClaw Documentation](https://docs.openclaw.ai)
- [Ollama Documentation](https://ollama.ai/docs)
- [OpenRouter Documentation](https://openrouter.ai/docs)

---

**Maintained by:** [rejaulalomkhan](https://github.com/rejaulalomkhan)
