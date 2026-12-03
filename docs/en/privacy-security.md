# Privacy, security, and limitations

This page records behavior observed in the reviewed Nexora v0.9.0 package. It is not a security certification or a guarantee about third-party providers.

## Credentials

- The setup scripts write optional API keys as plaintext JSON in `research-keys.json` on the user's computer. No encryption or access-control mechanism is documented in the package.
- Keep this file local and private. Do not commit, upload, email, or attach it to an issue. Report setup problems with key names only, never key values.
- The scripts' prompts hide typed input, but the saved file remains readable as ordinary text.
- When `FRED_API_KEY` is configured, `free_data.py` includes it in query parameters sent to FRED API endpoints. The keyless `fredgraph.csv` fallback avoids including a key and provides less metadata.

## Information sent to providers

Using a connector or API sends the request needed for that action to the selected service. Optional free AI tools receive the prompts or records submitted for a second opinion or classification. The package warns that Gemini free-tier content may be used to improve Google products.

The research skill instructs users not to send private files, personal data, or unpublished work to connectors or AI APIs. This is usage guidance, not a technical filter that prevents sensitive content from being submitted. Review prompts and files before sending them. Check each provider's current terms and data handling directly.

## Reporting a concern

For a suspected vulnerability, do not include credentials, private data, or exploit payloads in a public issue. The repository does not currently document a private security-reporting channel; maintainers should provide one before security reports are requested publicly. For ordinary defects and product ideas, use the [issue forms](../../.github/ISSUE_TEMPLATE/).

## Scope and limitations

The package includes remote MCP connector configuration and scripts that make outbound API requests. This documentation does not audit provider infrastructure, the Claude host, or every possible data flow. No license or security certification is implied.

## Product limitations documented by the package

- Connector, API, and AI-provider availability depends on the user's account, network access, service limits, and current provider behavior. The package notes that network allowlists may block some public-data and free-AI APIs.
- Agent Reach is optional; the package says login channels reuse the user's Chrome login and recommends a secondary account. It describes X, Facebook, and Instagram channels as experimental and subject to breakage when platforms change.
- Research outputs can contain errors. The package advises checking important claims and numbers against original sources.
- Supported Claude hosts/versions, public installation steps, and ChatGPT compatibility remain unverified; see [installation status](installation.md).
