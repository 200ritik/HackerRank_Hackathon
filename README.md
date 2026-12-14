# Campaign Intelligence Agent
### HackerRank Orchestrate — December 2026

An evidence-driven marketing decision agent that analyzes campaign performance, evaluates advertising creatives, and recommends how clients should manage their remaining campaign budgets.

## 1. Problem Overview

Marketing teams need to decide which advertisements deserve additional investment, which markets and placements are eligible, and when spending should be paused because the available evidence is insufficient.

This project uses a Python-based agent architecture with LangGraph and an LLM to analyze campaign requests, retrieve supporting evidence, interpret performance metrics, and generate structured recommendations.

The system is designed to consider:

- Client campaign objectives and primary success metrics.
- Secondary performance constraints.
- Historical ad delivery and conversion outcomes.
- Completed A/B test comparisons.
- Ad eligibility, market scope, and spending limits.
- Creative copy, images, and video evidence where relevant.
- The reporting cutoff (`as_of`) for each decision.

## 2. Architecture

The solution separates deterministic data processing and financial constraints from LLM-based reasoning.

```text
Marketing Request (CSV)
          |
          v
   Campaign Brief
          |
          v
 Budget & Request Extraction
          |
          v
   Evidence Retrieval Tools
          |
          v
      LangGraph
          |
          +---- Evidence Analysis
          |
          +---- LLM Interpretation
          |
          +---- Recommendation Generation
          |
          v
  Allocation & Validation
          |
          v
       output.csv
```

### Main Components

| Component | Responsibility |
|---|---|
| `main.py` | Loads requests, extracts campaign information, orchestrates execution, and generates output. |
| `Tools/` | Retrieves campaign, ad, delivery, outcome, scope, limit, and A/B test information. |
| `graph/` | Coordinates the workflow using LangGraph nodes and shared state. |
| `llm/` | Contains the LLM client, prompts, schemas, and marketing reasoning logic. |
| `evaluation/` | Contains evaluation documentation and usage reporting. |

## 3. Technology Stack

- **Python** — application and data-processing logic.
- **LangGraph** — workflow orchestration.
- **LangChain** — LLM integration.
- **Google Gemini** — campaign interpretation and recommendation generation.
- **SQLite** — structured campaign and performance data.
- **Pydantic** — structured output validation.
- **CSV / JSON** — input and submission formats.

## 4. Data Sources

The agent uses the supplied campaign dataset and supporting evidence databases.

| Source | Purpose |
|---|---|
| `marketing_requests.csv` | Client questions, campaign IDs, decision dates, and request budgets. |
| `campaign_briefs/` | Campaign objectives, budgets, audiences, and success criteria. |
| `ads.sqlite` | Ad copy, creative metadata, and media references. |
| `case_scopes.sqlite` | Eligible markets, placements, audiences, and scope limits. |
| `delivery_report.sqlite` | Historical ad delivery and spending. |
| `outcome_reports.sqlite` | Qualifying conversions and business outcomes. |
| `secondary_reports.sqlite` | Quality and risk metrics. |
| `ad_limits.sqlite` | Ad-specific spending and fulfillment constraints. |
| `ab_tests.sqlite` | Completed experimental comparisons. |
| `video_segment_metrics.sqlite` | Video engagement by segment. |

All evidence must be interpreted relative to the request's reporting cutoff.

## 5. Budget Handling

Budget extraction is deterministic rather than delegated to the LLM.

The application extracts campaign-level budget information from campaign briefs using Python parsing and regular expressions. Request-level budgets are read separately from the request CSV.

The workflow keeps distinct values for:

- `total_budget_usd`
- `decision_budget_usd`
- `spent_to_date_usd`
- `testing_allowance_usd`

This separation helps prevent campaign-wide budgets, request-specific budgets, historical spending, and testing allowances from being confused.

## 6. LLM Reasoning

The LLM is responsible for interpreting marketing evidence and generating structured recommendations.

Its intended responsibilities include:

- Explaining primary metric performance.
- Checking secondary metric constraints.
- Interpreting completed A/B tests.
- Identifying limitations and missing evidence.
- Recommending creative improvements.
- Proposing controlled experiments.
- Producing evidence-backed rationales.

The LLM does not independently determine the campaign's financial limits.

**Current limitation:** Performance analysis does not yet reliably drive a performance-weighted dollar allocation. The allocator uses deterministic financial and eligibility logic, and should not be represented as an optimizer that consistently gives higher-performing ads a larger budget share.

## 7. Allocation and Validation

The allocation stage is responsible for applying financial constraints and producing structured allocation results.

A future improvement is to make allocation explicitly performance-driven by:

1. Calculating comparable cost-per-outcome metrics.
2. Checking evidence quality and completed experimental comparisons.
3. Enforcing secondary metric thresholds.
4. Applying ad, market, and campaign spending limits.
5. Ranking eligible ads using evidence-backed performance.
6. Allocating more budget to stronger performers when the evidence supports it.
7. Leaving unsupported budget unallocated.

Equal allocation should not be treated as evidence of performance optimization.

## 8. Installation

Python 3.10 or later is recommended.

Clone the repository:

```bash
git clone https://github.com/interviewstreet/hackerrank-orchestrate-december26.git
cd hackerrank-orchestrate-december26
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_api_key
GEMINI_MODEL=gemini-2.5-flash
LLM_TEMPERATURE=0
```

Keep API keys private. Never include `.env` in submission archives.

## 9. Run the Agent

Run the complete workflow:

```bash
python code/main.py
```

For a smaller test run:

```bash
python code/main.py --limit 1 --workers 1
```

Use one worker when operating under restrictive API rate limits.

The application generates `output.csv` in the repository root.

## 10. Output Format

The generated CSV follows the required challenge schema:

```text
case_id,
allocations_json,
unallocated_budget_usd,
decision_metrics_json,
creative_recommendations_json,
comparisons_json,
evidence_refs_json,
rationale
```

Each row represents one campaign decision.

The JSON fields contain structured allocation recommendations, performance interpretations, creative recommendations, comparisons, and supporting evidence references.

The output should contain one record for every scored request, with valid JSON and the exact required column order.

## 11. Evaluation

The evaluation process should examine:

- Correct use of campaign and request budgets.
- Ad and placement eligibility.
- Primary metric interpretation.
- Secondary metric compliance.
- Evidence references and reporting cutoffs.
- A/B test interpretation.
- Creative recommendations.
- Allocation validity and budget reconciliation.
- Quality and consistency of the final rationale.

Evaluation results and usage information are documented in:

```text
evaluation/
├── evaluation.md
└── usage_report.md
```

## 12. Limitations and Future Improvements

Current limitations:

- Budget extraction relies on deterministic text parsing.
- LLM reasoning does not consistently translate into performance-weighted dollar allocations.
- API rate limits can affect large-scale execution.
- Missing or incomplete evidence can prevent confident recommendations.
- Creative analysis depends on the availability and quality of referenced media evidence.

Planned improvements:

- Performance-weighted budget optimization.
- Confidence-aware allocation decisions.
- Stronger evidence sufficiency checks.
- More robust budget extraction and validation.
- Controlled experiment design and measurement.
- Improved retry, rate-limit, and error-handling strategies.
- Expanded automated evaluation.

## 13. Project Goal

The goal is to build a transparent marketing decision agent that connects campaign objectives, real performance evidence, creative analysis, and financial constraints into explainable recommendations.

The system should not spend money simply because a budget is available. It should recommend investment only when the evidence and campaign constraints support that decision.

---

**Project:** HackerRank Orchestrate — December 2026  
**Challenge:** Are the Campaigns Working?  
**Repository:** [hackerrank-orchestrate-december26](https://github.com/interviewstreet/hackerrank-orchestrate-december26)
