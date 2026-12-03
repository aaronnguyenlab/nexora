# Nexora

**Go deeper. Think further.**  
Deep Research & Analytical AI

## Visual identity

<details>
<summary>View the Nexora logo system and launch-poster artwork</summary>

<p><img src="assets/brand/nexora-logo-system.png" alt="Nexora logo system showing horizontal and stacked logos, app icon, monochrome variants, and brand badge" width="720"></p>

<p><img src="assets/brand/nexora-launch-poster.png" alt="Tall Nexora launch-poster artwork with its tagline and panels for problem structuring, evidence gathering, fact versus assumption, and deliverables" width="420"></p>

The poster is shown as supplied; its promotional copy is artwork, not a separately verified feature or release statement. See the guides below for package-verified scope.
</details>

Nexora helps users structure complex research questions, gather evidence, and present findings with assumptions, source information, and research limitations made explicit.

## Included skills

- `/research` — Guided research workflow using SCQ, issue trees, hypotheses, source checks, and structured outputs.
- `/research-setup` — Setup guidance and connector-status checks.
- `/survey` — Guided questionnaire design and survey-response analysis.

The supplied Claude plugin package also includes research references, scripts for reports and data packs, sample data, and evaluation materials. Its package manifest identifies the version as **0.9.0**.

## Data sources and integrations

The package documentation describes optional integrations and public data sources, including academic research, web search, financial data, surveys, and macroeconomic datasets. Some integrations require the user to connect an account or provide their own API key. Availability and results depend on the connected service and should be checked for each project.

## Use responsibly

Research outputs are decision support, not a substitute for reviewing original sources, checking calculations, or exercising academic and professional judgment. Confirm important claims and numbers against primary sources and disclose limitations.

## Package and compatibility

The reviewed v0.9.0 package is a Claude plugin. A ChatGPT-specific package has not been provided or verified. No public GitHub Release is published yet.

The package setup scripts save optional provider credentials as plaintext in `research-keys.json` on the user's computer. Keep that file private; do not commit, upload, or share it. When used, connected providers and optional AI services receive requests or prompt content needed for the selected action. Gemini's free tier may use submitted content to improve Google products. The plugin's privacy guidance is not a technical filter, so review inputs and do not send private files, personal data, or unpublished work to external services.

When `FRED_API_KEY` is configured, `free_data.py` includes it in query parameters sent to FRED API endpoints. Its keyless `fredgraph.csv` fallback does not include a key and provides less metadata.

No license or notice file is included in the repository or reviewed package. Licensing and redistribution terms have not been specified here; this README does not assign a license.

## Documentation

- [README tiếng Việt](README.vi.md)
- [Documentation index](docs/README.md)
- [User guide (English)](docs/en/user-guide.md) · [Hướng dẫn sử dụng (Tiếng Việt)](docs/vi/huong-dan-su-dung.md)
- [Installation status (English)](docs/en/installation.md) · [Tình trạng cài đặt (Tiếng Việt)](docs/vi/cai-dat.md)
- [Privacy, security, and limitations (English)](docs/en/privacy-security.md) · [Quyền riêng tư, bảo mật và giới hạn (Tiếng Việt)](docs/vi/quyen-rieng-tu-bao-mat.md)
- [QA and testing](docs/en/qa-testing.md) · [Package-sourced changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md) · [Support](SUPPORT.md) · [Proposed roadmap](ROADMAP.md)

Nexora is part of [AI for Academic Productivity](https://github.com/aaronnguyenlab/ai-academic-productivity), alongside [Veyra](https://github.com/aaronnguyenlab/veyra) and [Voxa](https://github.com/aaronnguyenlab/voxa).
