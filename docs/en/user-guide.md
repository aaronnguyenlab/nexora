# User guide

This guide summarizes the workflows documented in the reviewed Nexora v0.9.0 Claude plugin package. It does not confirm that any connector is available in a particular account or that the package is installed. See [installation status](installation.md) before attempting setup.

## Choose a workflow

| Skill | Purpose |
|---|---|
| `/research` | Structure a question with SCQ, an issue tree, and hypotheses; plan research; gather and verify evidence; and prepare a summary and requested report/data-pack files. |
| `/research-setup` | Check connector and optional API-key setup, then guide the user through selected setup steps. |
| `/survey` | Design a questionnaire, optionally create it through Tally, and analyze responses when that connector is available. |

The research workflow is intended to make assumptions, evidence, data periods, citations, and limitations explicit. Its research outputs are decision support, not a substitute for checking original sources or exercising academic and professional judgment.

## Sources and optional services

The package configures these MCP connectors: Parallel Search, OpenAlex, Consensus, Bigdata.com, Alpha Vantage, and Tally. Zacks Data is described as optional and is not bundled. Google Drive, Sheets, and Docs are recommended as separately connected services. Public-data scripts cover World Bank, IMF DataMapper, and FRED data. Agent Reach is an optional local integration for social-media research.

Optional free AI providers (Gemini, Groq, OpenRouter, and Cerebras) provide second opinions or help label batches; the package says AI output is not a source. Each connector or provider must be checked in the user's environment before relying on it. Availability, account requirements, rate limits, and results may change.

## Review outputs

- Check important figures against the cited source, including value, unit, period, and publication date.
- Treat provider responses and AI opinions as evidence to review, not as verified facts.
- Review the report, data pack, assumptions, and limitations before sharing or submitting them.
- Follow course or workplace rules for AI-assisted work.

For credential handling, data flows, and product limitations, read [Privacy, security, and limitations](privacy-security.md). Do not send private files, personal data, or unpublished work to external services.

## Compatibility

The reviewed artifact is a Claude plugin. A ChatGPT-specific package has not been provided or verified. The exact supported Claude products and versions are not documented here; see [installation status](installation.md).
