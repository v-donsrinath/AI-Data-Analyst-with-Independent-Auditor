# AI Data Analyst with Independent Auditor

An n8n-based business intelligence workflow that analyzes sales CSV files, independently cross-checks numerical results, and uses Google Gemini to answer business questions. It produces a downloadable HTML report with charts, audit results and AI insights.

## Problem statement

AI-generated business analysis can contain incorrect or unsupported numbers. This project separates deterministic calculations from AI interpretation and checks selected metrics before presenting them to the user.

## Features

- Single form submission for a CSV file and a business question.
- CSV schema and value validation.
- Completed-sales analysis excluding refunded transactions.
- Separate JavaScript calculation and audit branches.
- PASS/FAIL verification with discrepancy reporting.
- Gemini-powered question answering with a Calculator tool.
- Numerical report fallback when the AI request fails and the workflow continues.
- Downloadable HTML dashboard with browser Print / Save as PDF support.
- No external application database required.

## Architecture

```mermaid
flowchart TD
    A[Form submission] --> B[Extract CSV]
    B --> C[Validate dataset]
    C --> D[Primary calculations]
    C --> E[Independent audit calculations]
    D --> F[Merge]
    E --> F
    F --> G[Auditor verification]
    G --> H[Final verified report]
    H --> I[AI Agent]
    J[Google Gemini] -. Chat model .-> I
    K[Calculator] -. Tool .-> I
    I --> L[Generate HTML report]
    L --> M[Convert to file]
    M --> N[Download report]
```

## Technology stack

| Technology | Purpose |
| --- | --- |
| n8n | Workflow orchestration and forms |
| JavaScript | Validation, aggregation, auditing and report generation |
| Google Gemini | Natural-language analysis |
| Calculator tool | Additional arithmetic when needed |
| HTML and CSS | Report layout and visual comparisons |
| CSV and JSON | Input data and workflow configuration |

## Getting started

1. Install or open a compatible n8n instance. For local setup, see the [n8n installation documentation](https://docs.n8n.io/hosting/installation/).
2. Create a workflow and select **Import JSON** (or the equivalent import-from-file option).
3. Import `AI_Data_Analyst_GitHub.json`.
4. Open **Google Gemini Chat Model**, create your own Google Gemini credential using an API key from [Google AI Studio](https://aistudio.google.com/apikey), and select a model available to your account that supports tool calling. The exported configuration uses `models/gemini-3-flash-preview`; availability may change.
5. Save the workflow and click **Execute workflow**. Open the test form, upload a compatible CSV and enter a question once.
6. Submit and download the generated HTML report. Open it in a browser; use **Print / Save as PDF** if needed.

For numerical-only testing, deactivate the AI Agent so that it passes its input through. Reactivate it after configuring credentials. A missing credential may prevent execution before runtime fallback can operate.

## Input format

The CSV must include these case-sensitive headers. Sales represents the total transaction value, not a unit price. Quantity must be a positive integer. Status must be `Completed` or `Refunded`.

```csv
OrderID,Region,Product,Sales,Quantity,Status
1,Hyderabad,Laptop,60000,1,Completed
2,Mumbai,Phone,25000,1,Completed
3,Delhi,Tablet,18000,1,Refunded
```

The above is an illustrative dataset, not the original test dataset.

Example question: `Which product has the highest completed sales?`

## Verification and testing

The primary and independent branches calculate sales separately. The auditor compares overall totals, regional and product revenue, highest performers and average order value. AI-generated text is not independently verified.

Results observed during development using a 12-record sample:

| Metric | Result |
| --- | --- |
| Completed orders | 10 |
| Completed sales | ₹394,000 |
| Average order value | ₹39,400 |
| Highest revenue region | Hyderabad |
| Highest revenue product | Laptop |
| Configured audit checks | 13 passed, 0 failed |

Development also demonstrated rejection of an invalid CSV and report generation after a deliberately invalid Gemini model caused an API error. These are observed development results, not a comprehensive automated test suite.

## Security and limitations

- Configure credentials inside n8n; never commit API keys or credential exports.
- Use synthetic or authorized datasets. The AI receives the question and aggregated report data, which are sent to the model provider.
- The workflow is designed for the specified sales schema, not arbitrary datasets.
- All-refunded datasets are not currently handled safely. Duplicate order IDs are not checked; completed records are counted as orders.
- Audit checks cover selected metrics, not every report field or the correctness of source data. Tied highest performers are not explicitly reported as ties.
- AI recommendations and additional AI calculations are not independently audited and do not guarantee future growth.
- API availability, quota and model compatibility depend on the configured provider account.

## Sample files and quick testing

| Dataset | Expected result |
| --- | --- |
| `datasets/sales_dataset.csv` | 12 records, 10 completed, INR 394,000 revenue, 13 checks on this sample |
| `datasets/sales_dataset_test2.csv` | 8 records, 7 completed, INR 245,000 revenue, Delhi leads |
| `datasets/invalid_sales_dataset.csv` | Validation stops workflow before report generation |

The first CSV is a synthetic reconstruction matching the previously observed aggregate results, not the original uploaded file. The second and invalid CSVs reproduce the test examples used during development. The original reports are actual development outputs, not newly generated from the reconstructed CSV. Deactivate the AI Agent to test numerical results without API calls.

Short test question: `Which region has the highest completed sales?`

## Project files

- `AI_Data_Analyst_GitHub.json` — importable workflow, with credential references removed.
- `datasets/` — sample valid and invalid CSVs.
- `sample-reports/` — original development outputs: numerical PASS, deliberately injected mismatch FAIL, successful AI answer and second-dataset report with AI disabled.
- `screenshots/` — development execution evidence, including invalid CSV rejection and a deliberate model error followed by successful downstream execution.
- `.gitignore` — excludes common secret and local environment files.

The FAIL report uses an earlier report layout. Its green background is a historical display issue corrected in the current workflow. The API error screenshot demonstrates downstream execution after a model 404; the corresponding downloaded HTML was not independently inspected. The sanitized export has not been re-imported or executed in a fresh n8n instance.

## Execution evidence

![Workflow and API error handling](screenshots/Workflow_API_Error_Test.png)

![CSV validation](screenshots/CSV_Validation_Test.png)

![Numerical audit](screenshots/Audit_PASS.png)
