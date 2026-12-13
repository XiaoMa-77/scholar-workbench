# Scholar Workbench

[![Tests](https://github.com/XiaoMa-77/scholar-workbench/actions/workflows/ci.yml/badge.svg)](https://github.com/XiaoMa-77/scholar-workbench/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/XiaoMa-77/scholar-workbench)](https://github.com/XiaoMa-77/scholar-workbench/releases)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[中文](README.md) · [English](README_EN.md) · [Mobile Preview](docs/desktop-integrated-mobile.png) · [Survey Preview](docs/survey-preview.png) · [Design](DESIGN.md) · [Changelog](CHANGELOG.md)

**An all-in-one academic literature workbench uniting multi-source search (arXiv + OpenAlex), citation analysis (Semantic Scholar / OpenAlex), PDF figure inventory, cross-paper comparison, on-demand digests, structured surveys, and an MCP server — shared across Desktop GUI, CLI, and AI agents.**

![Scholar Workbench desktop search UI with sample data](docs/desktop-integrated.png)

## Quick Start

Requires **Python 3.11+**. Core search, rule-based surveys, and on-demand digests require **no LLM API key**.

```bash
git clone https://github.com/XiaoMa-77/scholar-workbench.git
cd scholar-workbench
python -m venv .venv
# Activate .venv, then install the extras you need:
python -m pip install -e ".[desktop,pdf]"         # Desktop UI + PDF figure pipeline
# Or install everything including MCP server:
python -m pip install -e ".[pdf,desktop,mcp]"
```

Launch the desktop app or run your first literature survey:

```bash
scholar-workbench desktop
scholar-workbench survey "vision transformer object tracking" --limit 6 --out reports/tracking --no-llm
```

![Literature review pipeline](docs/pipeline.png)

## Capabilities

| Capability | Details | Interface |
| --- | --- | --- |
| Multi-Source Discovery | Merges and deduplicates arXiv preprints and OpenAlex journal/conference papers (Unicode-safe title & versioned arXiv DOI normalization) | Desktop / CLI / MCP |
| Citation & Impact | Queries Semantic Scholar with automatic OpenAlex fallback | Desktop |
| Optional LLM Reranking | Relevance scoring, rationale, abstract translation, and survey prose polish (any OpenAI-compatible API) | Desktop / Digest / Survey |
| PDF & Figure Inventory | Streaming cached downloads, embedded image extraction, caption matching, figure/table candidate listing | Survey Pipeline |
| Cross-Paper Comparison | Method tags, TF-IDF distinctive terms, abstract Jaccard similarity, heuristic clustering, comparison tables | Survey Pipeline |
| Structured Surveys & Exports | Deterministic fact tables, paper cards, references, CSV / Markdown / BibTeX export, and offline `--offline` replay | Desktop / CLI / MCP |
| On-Demand arXiv Digests | Weighted keyword scoring with historical deduplication (`scholar-workbench digest` or manual GitHub Actions workflow) | CLI / Manual Actions |

![Sample generated literature survey](docs/survey-preview.png)

## CLI Commands

```bash
scholar-workbench search "vision transformer" --source all --limit 20
scholar-workbench search "robot learning" --source openalex --venues-only --limit 10
scholar-workbench survey "contrastive learning" --limit 6 --out reports/contrastive
scholar-workbench survey "contrastive learning" --limit 6 --out reports/replay --offline
scholar-workbench digest --config config.example.yaml --top 20 --no-llm
scholar-workbench desktop
```

## MCP Server Integration

Connect Scholar Workbench to Claude Desktop, Codex, Antigravity, or any stdio MCP client (`mcp>=1.2,<2`):

```json
{
  "mcpServers": {
    "scholar-workbench": {
      "command": "/absolute/path/to/scholar-workbench/.venv/bin/python",
      "args": ["-m", "litreview.mcp_server"]
    }
  }
}
```

Exposed tools:
- `litreview_search(query, limit=8)` — normalized, deduplicated paper JSON from the shared discovery layer
- `litreview_survey(query, limit=6, out_dir=".")` — full Markdown survey with source/PDF warnings

## Optional LLM Configuration

Set `LLM_API_KEY`, `LLM_BASE_URL`, and `LLM_MODEL` environment variables (or save via Desktop Settings to `~/.litreview/config.json`). Without a key, all workflows fall back cleanly to deterministic rule-based scoring and fact tables.

## Python API

```python
from litreview.agent import LitReviewAgent
from litreview.discovery import DiscoverySource

agent = LitReviewAgent(
    discovery=DiscoverySource(source="all", categories=["cs.CV"], days=90),
    use_llm=False,
)
papers = agent.search("object tracking", limit=6)
result = agent.run("object tracking", papers=papers, limit=6, out_dir="reports/tracking", pdf=True)
print(result.report_path)
```

## Testing & CI

**115 offline tests passing with 89% coverage** across Python 3.11, 3.12, and 3.13 (all network/LLM calls mocked):

```bash
python -m pip install -e ".[pdf,mcp,dev]"
python -m pytest tests -q
python -m ruff check src
python -m build
```

## License

[MIT License](LICENSE) © 2026 XiaoMa-77. External metadata and PDFs remain subject to arXiv, OpenAlex, and Semantic Scholar terms.
