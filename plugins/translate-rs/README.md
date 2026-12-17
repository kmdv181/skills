# Translate-RS

Serbian ↔ Russian / English translation skill for Claude Code and Codex. Version **0.45.0**.

Translate text and supported documents with no commentary, eight contextual glossaries (367 entries), and optional style, target-language and script controls. Serbian defaults to contemporary Ekavian Latin script. The skill uses the host’s language and local document-processing capabilities, not an external translation API.

## Install

Claude Code:

```
/plugin marketplace add kmdv181/skills
/plugin install translate-rs@kmdv181-skills
```

Codex:

```sh
codex plugin marketplace add kmdv181/skills
codex plugin add translate-rs@kmdv181-skills
```

If you already added this marketplace, refresh it instead. Start a new session after installation. Invoke the Translate-RS skill explicitly in the client’s skill selector. In Claude Code use `/translate-rs:translate-rs`; in Codex select the installed Translate-RS skill using the skill picker. Pass only the text to translate or designate the current file as a translation input.

## Usage

| Input | Example output |
|---|---|
| Доброе утро! | Dobro jutro! |
| Good morning! | Dobro jutro! |
| Kako ste? (fresh chat) | Как вы? |
| SR cyrillic: Good morning. | Добро јутро. |
| EN formal: Пришлите счёт. | Please send the invoice. |

Russian, English and other non-Serbian sources default to Serbian. Serbian, Croatian, Bosnian and Montenegrin default to Russian unless the latest identifiable Russian or English translation source in the current chat was English. Use a leading target prefix to override selection for the current message.

Supported host-dependent file inputs include TXT, Markdown, CSV, DOCX, XLSX, PDF and readable images up to 20 MB per file. Attach files to the latest message or explicitly designate them as current translation inputs in the CLI. The workflow preserves supported formatting and protected data, returns only current-message results, and reports errors when reliable reconstruction is unavailable. Document processing and OCR depend on the client and model.

## Privacy and limitations

No external translation API, MCP server or executable code is bundled. Files are processed only with available host or local capabilities. Output quality and supported file formats depend on the client, model, and available tools. If the required file tools are unavailable, the skill returns an error rather than a partial document. The GitHub marketplace is not the official ChatGPT Plugins Directory.

If a separate session-wide language rule such as `lang` conflicts with translation-only output, disable that plugin for the translation session. The `lang` plugin is unchanged.

## License

MIT — see the repository's [LICENSE](../../LICENSE).

## Verification

The private ChatGPT v0.45.0 passed manual translation and sequential-attachment tests. The CLI port adds explicit invocation and current-file scoping. CLI installation and behavior are reported separately; a successful install alone is not evidence of translation quality.
