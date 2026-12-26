# Local Deck AI

**Turn documents into a deck you can review, edit, and export locally.**

![Conceptual workflow: source documents, local Ollama, validated JSON and review, then PPTX, HTML or optional PDF](docs/assets/local-deck-hero.svg)

*Conceptual workflow, not a screenshot.*

Local Deck AI is a TypeScript tool for turning Markdown, TXT, PDF, and DOCX into structured presentations with Ollama. The model drafts slide content; deterministic code owns the layout. Review the draft before exporting it instead of treating the first model response as the finished deck.

[日本語](#日本語) · [Usage reference](docs/usage-reference.md) · [Architecture](docs/architecture.md) · [CI results](https://github.com/codetea-ping999/local-deck-ai/actions/workflows/ci.yml)

## What you can do

- **Create from your documents.** Extract text, summarize long inputs, and generate validated Presentation JSON using a local Ollama model by default.
- **Stay in control.** Use the browser-based editor to review the outline, edit or reorder slides, regenerate individual slides, and inspect quality warnings.
- **Render consistently.** Export PPTX or HTML, use theme JSON, or render with a PPTX template and its explicit mapping sidecar. PDF export requires LibreOffice.
- **Bring source context.** Index documents with Ollama embeddings, retrieve relevant chunks, and resolve citations into slides and speaker notes. See [RAG details](docs/rag.md).

## Try it locally

Requirements: Node.js 20+, npm 10+, and a running Ollama server with a JSON-capable model. Install LibreOffice only if you need PDF output. The example model is optional; choose one available on your machine.

```bash
git clone https://github.com/codetea-ping999/local-deck-ai.git
cd local-deck-ai
npm ci
npm run build

# In a separate terminal, start Ollama if it is not running: ollama serve
ollama pull qwen3:8b

npm run gui
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173). Upload a document (try [examples/ai-training.md](examples/ai-training.md)), select a model, generate an outline, review the slides, and export.

Prefer the command line?

```bash
npm run generate -- examples/ai-training.md --model qwen3:8b --output output/ai-training.pptx
```

For RAG, install an embedding model such as `ollama pull nomic-embed-text`. Full CLI examples, theme and template setup, saved JSON, and troubleshooting: [usage reference](docs/usage-reference.md).

## Design and verification

```text
Document → text extraction → Ollama → schema and quality checks
                                     → reviewable JSON → deterministic renderer
```

Run the repository's complete verification harness:

```bash
npm run verify
```

This runs type checks, the test suite, a mock document-to-PPTX smoke test, the build, and a package dry run. Automated checks do not require an Ollama instance. They are not a guarantee of real-model output quality. See the [implemented roadmap](docs/roadmap.md), [CI history](https://github.com/codetea-ping999/local-deck-ai/actions/workflows/ci.yml), and [agent development guide](docs/agent-development.md).

**Limitations:** inputs are text-extracted (10 MiB maximum; no OCR workflow is documented). Local Ollama is the default; configuring another host can send content off-device. Drafts are not automatically saved. PPTX templates need mapping sidecars; PDF requires `soffice`. Generated content and citations still need human review.

[MIT License](LICENSE)

## 日本語

**ローカルLLMで、文書からレビュー可能なプレゼン資料を作成するツールです。**

Markdown・TXT・PDF・DOCXのテキストをOllamaへ渡し、スライドの下書きを構造化JSONとして生成します。レイアウトは専用レンダラーが担当し、ブラウザでスライドの編集・並べ替え・個別再生成・品質警告の確認を行ってから、PPTX・HTML・PDF（LibreOfficeが必要）に出力できます。

- 上記の手順でセットアップし、`npm run gui` からブラウザを開きます。
- [CLI、テーマ、テンプレート、トラブル対処](docs/usage-reference.md) · [実装状況](docs/roadmap.md) · [RAG仕様](docs/rag.md) · [アーキテクチャ](docs/architecture.md)
- ローカル接続が既定です。別ホストの設定時はデータの送信先に注意し、生成内容と引用は確認してください。入力は最大10 MiB、下書きは自動保存されません。

CodeTea · Local-first tools, built for practical workflows.
