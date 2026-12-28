<div align="right">

**English** | [中文](README.zh-CN.md)

</div>

<div align="center">

<img src="assets/icon.png" width="128" alt="data-check icon">
<br/>

<h1>DataCheck</h1>

<h3>Multi-Dimensional Data Quality Validation with Statistical Anomaly Detection</h3>

<p><em>Automated quality gate for LLM training data — composable rules, IQR / Z-score anomaly detection, auto-fix, and report diffs.</em></p>

[![CI](https://github.com/knowlyr/data-check/actions/workflows/ci.yml/badge.svg)](https://github.com/knowlyr/data-check/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/knowlyr-datacheck?color=blue)](https://pypi.org/project/knowlyr-datacheck/)
[![Downloads](https://img.shields.io/pypi/dm/knowlyr-datacheck?color=green)](https://pypi.org/project/knowlyr-datacheck/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
<br/>
[![MCP Tools](https://img.shields.io/badge/MCP_Tools-11-purple.svg)](#mcp-server)
[![Rules](https://img.shields.io/badge/Rules-9_builtin-orange.svg)](#quality-rules)
[![Report Formats](https://img.shields.io/badge/Reports-Markdown%20·%20JSON%20·%20HTML-red.svg)](#quick-start)

[Project Page](https://knowlyr.com/en/opensource/data-check.html) · [Installation](#installation) · [Quick Start](#quick-start) · [Quality Rules](#quality-rules) · [Anomaly Detection](#anomaly-detection) · [MCP Server](#mcp-server) · [Architecture](#architecture) · [Formal Framework](#formal-framework) · [Ecosystem](#ecosystem) · [References](#references)

</div>

---

**DataCheck** (`knowlyr-datacheck`) is a quality gate for LLM training data. It combines 9 built-in validation rules, YAML custom rules, zero-dependency IQR / Z-score statistical anomaly detection, optional LLM semantic checks, auto-fix (deduplication, whitespace trimming, PII redaction), and before/after report diffs across Markdown, JSON, and HTML reports.

## Installation

```bash
pip install knowlyr-datacheck
```

<details>
<summary>Optional dependencies</summary>

```bash
pip install knowlyr-datacheck[stats]    # Statistical extras (numpy, scipy)
pip install knowlyr-datacheck[mcp]      # MCP server
pip install knowlyr-datacheck[llm]      # LLM semantic checks (Anthropic / OpenAI)
pip install knowlyr-datacheck[yaml]     # YAML custom rules
pip install knowlyr-datacheck[watch]    # File watch mode
pip install knowlyr-datacheck[all]      # All extras
```

</details>

## Quick Start

### CLI

```bash
# Basic check (supports JSON, JSONL, CSV; includes anomaly detection when n >= 10)
knowlyr-datacheck check data.json

# Validate with a schema and write a Markdown or HTML report
knowlyr-datacheck check data.json -s schema.json -o report.md
knowlyr-datacheck check data.json -o report.html -f html

# Enforce a pass-rate threshold in CI
knowlyr-datacheck check data.json --threshold 0.9 --strict

# End-to-end check -> auto-fix -> diff loop
knowlyr-datacheck check data.jsonl -o report_v1.json -f json
knowlyr-datacheck fix data.jsonl -o fixed.jsonl --strip-pii
knowlyr-datacheck check fixed.jsonl -o report_v2.json -f json
knowlyr-datacheck diff report_v1.json report_v2.json
```

<details>
<summary>Python SDK</summary>

```python
from datacheck import DataChecker, QualityReport

checker = DataChecker()
result = checker.check_file("data.json", schema_path="schema.json")

report = QualityReport(result)
report.print_summary()
report.save("./report.md")
```

</details>

<details>
<summary>Schema Inference, Batching, Watch &amp; DataRecipe Integration</summary>

```bash
# Infer a schema from existing data
knowlyr-datacheck infer data.jsonl -o schema.json

# Recursively check a directory and sample large datasets
knowlyr-datacheck check ./data/ --pattern "*.jsonl" -o report.html -f html
knowlyr-datacheck check data.jsonl --sample 1000

# Watch a directory with debounce
knowlyr-datacheck watch ./data/ --debounce 3 --ruleset sft

# LLM-assisted quality check (Anthropic / OpenAI)
knowlyr-datacheck check data.json --ruleset llm
knowlyr-datacheck check data.json --ruleset llm --llm-provider openai

# Validate DataRecipe analysis outputs
knowlyr-datacheck validate ./analysis_output/my_dataset/
```

</details>

---

## Quality Rules

9 built-in rules across 4 preset rulesets (`default`, `sft`, `preference`, `llm`):

| Rule ID | Severity | Description |
|:---|:---|:---|
| `required_fields` | Error | Verifies required fields exist |
| `non_empty` | Error | Verifies key fields are non-empty |
| `format_valid` | Error | Validates field data types |
| `score_valid` | Error | Checks score range bounds |
| `length_bounds` | Warning | Checks text length limits |
| `pii_detection` | Warning | Detects emails, phone numbers, and ID numbers |
| `garbled_text` | Warning | Flags garbled / corrupted characters |
| `repetitive_text` | Warning | Flags excessive repetition within text |
| `language_consistency` | Info | Checks language consistency (ZH/EN/JA/KO/RU/AR/TH) |

<details>
<summary>YAML custom rules</summary>

```yaml
# rules.yaml
rules:
  - field: instruction
    check: min_length
    value: 10
    severity: error

  - field: response
    check: max_length
    value: 10000
    severity: warning

  - field: category
    check: enum
    values: ["qa", "chat", "code", "math"]
    severity: error
```

```bash
knowlyr-datacheck check data.json --rules-file rules.yaml
```

</details>

---

## Anomaly Detection

Pure-Python IQR and Z-score anomaly detection runs automatically when sample count $\geq 10$, covering both numeric values (e.g., `score=999`) and string lengths (abnormally short/long text):

```python
from datacheck.anomaly import detect_anomalies

anomalies = detect_anomalies(samples)
for field, info in anomalies.items():
    print(f"{field}: {info['outlier_count']} outliers, range [{info['bounds']['lower']}, {info['bounds']['upper']}]")
```

---

## MCP Server

```json
{
  "mcpServers": {
    "knowlyr-datacheck": {
      "command": "uv",
      "args": ["--directory", "/path/to/data-check", "run", "python", "-m", "datacheck.mcp_server"]
    }
  }
}
```

| Tool | Description |
|:---|:---|
| `check_file` | Validate a data file |
| `check_directory` | Batch-validate a directory |
| `validate_schema` | Validate a schema file |
| `infer_schema` | Infer a schema from data |
| `detect_anomalies` | Run statistical anomaly detection |
| `fix_data` | Auto-fix (dedup, trim whitespace, redact PII) |
| `diff_reports` | Compare two quality reports |
| `list_rules` | List available rules |
| `validate_recipe` | Validate DataRecipe analysis outputs |
| `export_report` | Export quality reports |
| `llm_check` | Run LLM semantic evaluation |

---

## GitHub Actions &amp; CLI Reference

Use DataCheck directly as a CI data quality gate:

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: '3.12'
- run: pip install knowlyr-datacheck
- run: knowlyr-datacheck check data.json --threshold 0.9 --strict
```

<details>
<summary>Full CLI command list</summary>

| Command | Description |
|:---|:---|
| `knowlyr-datacheck check <file\|dir>` | Run quality checks |
| `knowlyr-datacheck check ... -s schema.json` | Specify schema |
| `knowlyr-datacheck check ... -o report.md` | Write report to file |
| `knowlyr-datacheck check ... -f html\|json\|md` | Select report format |
| `knowlyr-datacheck check ... --sample 1000` | Sample large datasets |
| `knowlyr-datacheck check ... --threshold 0.9` | Enforce pass-rate threshold |
| `knowlyr-datacheck check ... --ruleset sft\|preference\|llm` | Choose preset ruleset |
| `knowlyr-datacheck check ... --rules-file rules.yaml` | Load custom YAML rules |
| `knowlyr-datacheck infer <file> -o schema.json` | Infer schema |
| `knowlyr-datacheck fix <file> -o fixed.jsonl` | Auto-fix issues |
| `knowlyr-datacheck fix ... --strip-pii` | Redact PII |
| `knowlyr-datacheck diff <v1> <v2>` | Diff two reports |
| `knowlyr-datacheck watch <file\|dir>` | Watch for file changes |
| `knowlyr-datacheck validate <dir>` | Validate DataRecipe output |
| `knowlyr-datacheck rules` | List all rules |

</details>

---

## Architecture

```mermaid
graph LR
    D["Data Files<br/>JSON / JSONL / CSV"] --> S["Schema<br/>(Inferred or Defined)"]
    S --> R["Rule Engine<br/>9 Rules + YAML Custom"]
    R --> A["Anomaly Detector<br/>IQR / Z-score"]
    A --> L["LLM Evaluator<br/>(Optional)"]
    L --> Rep["Quality Report<br/>MD / JSON / HTML"]
    Rep --> Fix["Auto Fix<br/>Dedup · PII · Trim"]
    Fix --> Diff["Report Diff<br/>Before vs After"]

    style R fill:#0969da,color:#fff,stroke:#0969da
    style A fill:#8b5cf6,color:#fff,stroke:#8b5cf6
    style Rep fill:#2da44e,color:#fff,stroke:#2da44e
    style Fix fill:#e5534b,color:#fff,stroke:#e5534b
    style D fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style S fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style L fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Diff fill:#1a1a2e,color:#e0e0e0,stroke:#444
```

### Layered Architecture

| Layer | Module | Responsibility |
|:---|:---|:---|
| **Rules** | `rules/` | 9 built-in rules, YAML custom rules, 4 preset rulesets |
| **Anomaly** | `anomaly.py` | IQR / Z-score outlier detection for numeric values and text lengths |
| **Schema** | `schema.py` | Automatic inference of field types, constraints, and required keys |
| **Report** | `report.py` | Markdown, JSON, and HTML report generation |
| **Fix** | `fix.py` | Deduplication, whitespace cleanup, and PII redaction |
| **Diff** | `diff.py` | Report comparison quantifying before/after improvements |
| **LLM** | `llm/` | Anthropic / OpenAI evaluation of instruction clarity and relevance |
| **Watch** | `watch.py` | Debounced file-change re-validation |
| **Interface** | `cli.py` · `mcp_server.py` | CLI + 11 MCP tools |

---

## Problem Statement

Quality validation for LLM datasets commonly hits three issues:

| Core Problem | Formalization | Limitation of Ad-Hoc Scripts | DataCheck Approach |
|:---|:---|:---|:---|
| **Validation Fragmentation** | Checks live in one-off scripts and are rewritten per project | No reusable rule engine or standard presets | 9 built-in rules + YAML custom rules + 4 presets (`default`, `sft`, `preference`, `llm`) |
| **Anomaly Invisibility** | Distribution outliers ($\exists x \in D: \|x - \mu\| > k\sigma$) hide inside large files | Manual spot checks miss tail anomalies | Zero-dependency IQR / Z-score detection over numeric and length distributions |
| **Feedback Disconnection** | Validation and cleanup run separately without verifying improvement | No structured before/after measurement | End-to-end check → fix → report diff workflow |

---

## Formal Framework

### Quality Dimensions

Data quality is defined as a 4-dimensional vector $Q(D) = \langle Q_c, Q_u, Q_v, Q_a \rangle$:

| Dimension | Symbol | Metric | Rules |
|:---|:---|:---|:---|
| **Completeness** | $Q_c$ | $1 - \lvert\{x: \exists f \in F_{\text{req}}, x.f = \emptyset\}\rvert / \lvert D\rvert$ | `required_fields`, `non_empty` |
| **Uniqueness** | $Q_u$ | $1 - \lvert\text{dup}(D)\rvert / \lvert D\rvert$ | `duplicate`, `near_duplicate` |
| **Validity** | $Q_v$ | $1 - \lvert\{x: \neg \text{valid}(x)\}\rvert / \lvert D\rvert$ | `format_valid`, `length_bounds`, `score_valid` |
| **Compliance** | $Q_a$ | $1 - \lvert\{x: \text{pii}(x) \lor \text{garbled}(x)\}\rvert / \lvert D\rvert$ | `pii_detection`, `garbled_text` |

### Composite Quality Score

$$\text{Score}(D) = \frac{|\{x \in D : \text{pass}(x)\}|}{|D|} \times 100\%$$

| Pass Rate | Rating | Action |
|:---|:---|:---|
| $\geq 90\%$ | Excellent | Ready to use |
| $\geq 70\%$ | Good | Review warnings |
| $\geq 50\%$ | Fair | Fix errors before training |
| $< 50\%$ | Poor | Major data issues |

### Statistical Anomaly Detection

**IQR method** (default):

$$\text{outlier}(x) \iff x < Q_1 - 1.5 \cdot \text{IQR} \;\lor\; x > Q_3 + 1.5 \cdot \text{IQR}, \quad \text{IQR} = Q_3 - Q_1$$

**Z-score method**:

$$\text{outlier}(x) \iff \left|\frac{x - \mu}{\sigma}\right| > k, \quad k = 3$$

### Near-Duplicate Detection

n-gram Jaccard similarity:

$$J(A, B) = \frac{|G_n(A) \cap G_n(B)|}{|G_n(A) \cup G_n(B)|}$$

Records with $J(A, B) > \theta$ (default $\theta = 0.8$) are flagged as near-duplicates.

---

## Ecosystem

<details>
<summary>Architecture Diagram</summary>

```mermaid
graph LR
    Radar["Radar<br/>Discovery"] --> Recipe["Recipe<br/>Analysis"]
    Recipe --> Synth["Synth<br/>Generation"]
    Recipe --> Label["Label<br/>Annotation"]
    Synth --> Check["Check<br/>Quality"]
    Label --> Check
    Check --> Audit["Audit<br/>Model Audit"]
    Crew["Crew<br/>Deliberation Engine"]
    Agent["Agent<br/>RL Framework"]
    ID["ID<br/>Identity Runtime"]
    Crew -.->|Capability definition| ID
    ID -.->|Identity + memory| Crew
    Crew -.->|Trajectories + rewards| Agent
    Agent -.->|Optimized policies| Crew

    style Check fill:#0969da,color:#fff,stroke:#0969da
    style Crew fill:#2da44e,color:#fff,stroke:#2da44e
    style Agent fill:#8b5cf6,color:#fff,stroke:#8b5cf6
    style ID fill:#e5534b,color:#fff,stroke:#e5534b
    style Radar fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Recipe fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Synth fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Label fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Audit fill:#1a1a2e,color:#e0e0e0,stroke:#444
```

</details>

| Layer | Project | Description | Repo |
|:---|:---|:---|:---|
| Discovery | **AI Dataset Radar** | Dataset competitive intelligence and trend tracking | [GitHub](https://github.com/liuxiaotong/ai-dataset-radar) |
| Analysis | **DataRecipe** | Reverse analysis, schema extraction, cost estimation | [GitHub](https://github.com/knowlyr/data-recipe) |
| Production | **DataSynth** / **DataLabel** | LLM batch synthesis / lightweight annotation | [GitHub](https://github.com/knowlyr/data-synth) · [GitHub](https://github.com/knowlyr/data-label) |
| Quality | **DataCheck** | Rule validation, anomaly detection, distribution analysis, auto-fix | You are here |
| Audit | **ModelAudit** | Distillation detection, model fingerprinting | [GitHub](https://github.com/knowlyr/model-audit) |
| Identity | **knowlyr-id** | Identity system + AI employee runtime | — |
| Deliberation | **ensoul** | Structured dialectical deliberation, persistent memory, MCP-native | [GitHub](https://github.com/knowlyr/ensoul) |
| Agent Training | **knowlyr-gym** | Gymnasium-style RL framework, process reward models, SFT/DPO/GRPO | [GitHub](https://github.com/knowlyr/knowlyr-gym) |

---

## Development

```bash
git clone https://github.com/knowlyr/data-check.git
cd data-check
pip install -e ".[dev,mcp]" "mcp>=1.0,<2.0"
pytest
```

CI runs on GitHub Actions across Python 3.10–3.13. Tag pushes publish to PyPI and GitHub Releases automatically.

---

## References

- **Data Quality Dimensions** — Wang, R.Y. & Strong, D.M., 1996. *Beyond Accuracy: What Data Quality Means to Data Consumers.* Journal of Management Information Systems
- **Confident Learning** — Northcutt, C. et al., 2021. *Confident Learning: Estimating Uncertainty in Dataset Labels.* JAIR
- **Anomaly Detection** — Hodge, V. & Austin, J., 2004. *A Survey of Outlier Detection Methodologies.* Artificial Intelligence Review
- **Near-Duplicate Detection** — Broder, A., 1997. *On the Resemblance and Containment of Documents.* SEQUENCES
- **Data Cleaning** — Rahm, E. & Do, H.H., 2000. *Data Cleaning: Problems and Current Approaches.* IEEE Data Engineering Bulletin

---

## License

[MIT](LICENSE)

---

<div align="center">
<sub><a href="https://knowlyr.com/en/opensource/data-check.html">DataCheck</a> — multi-dimensional data quality validation with statistical anomaly detection</sub><br/>
<sub>Built by <a href="https://github.com/knowlyr">Knowlyr（集识光年）</a> · <a href="https://knowlyr.com">knowlyr.com</a> · <a href="https://knowlyrlab.com">Seven Eighths Lab</a></sub>
</div>
