# Healthy Aging Atlas Evidence — Gemini CLI extension

A read-only Gemini CLI extension for searching source-linked HAA supplement evidence, retrieving verified citations, querying the DOI-backed Evidence Density Map, and comparing evidence boundaries.

## Install

From this repository checkout:

```sh
gemini extensions install ./integrations/gemini-cli/healthy-aging-atlas
```

For local validation from this directory:

```sh
gemini extensions link .
```

Restart Gemini CLI after install or update, then run `/extensions list` and `/mcp list`. The extension requires no HAA account or API key.

## Example prompts

- Summarize the evidence for magnesium and sleep, with source links and limitations.
- Find verified PubMed citations for ashwagandha and sleep.
- Compare creatine and protein evidence for muscle health without recommending a product.

## Release metadata

- Extension name: `healthy-aging-atlas`
- Version: `1.0.0`
- Manifest: `gemini-extension.json` at archive/repository root
- Discovery topic: `gemini-cli-extension`
- Stable channel: default branch
- Referral campaign: `haa_integrations_v1`
- Tagged source: `gemini_cli`
- Authentication: none
- Privacy: https://healthyagingatlas.com/privacy/
- Terms: https://healthyagingatlas.com/terms/
- Support: https://healthyagingatlas.com/developers/

Google's gallery indexes tagged public GitHub repositories automatically. Creating the standalone public repository, adding its topic, or publishing a release is an external protected action and must follow the HAA approval record. Once published, use `gemini extensions install <approved-public-repository-url>`; do not advertise a repository URL until it exists and passes the release checks.

This extension is educational and not medical advice. Do not submit personal or sensitive health information.
