# Mal AI-Native Security Pipeline

A lightweight prototype of an AI-native security pipeline for
agent-assisted software delivery. The dashboard simulates the journey
from prompt to production, classifies risky prompts, scans submitted
code with a real security tool, uses an AI agent to triage findings, and
applies a deterministic merge gate.

> **Prototype note:** Git-provider, pull-request, merge, and production
> integrations may be simulated. Add the real repository and deployment
> URLs before submitting. This README uses a suggested Python stack;
> adjust commands to match the implementation.

## Workflow

``` mermaid
flowchart LR
 A[Prompt Intake] --> B[AI Code Generation]
 B --> C[Automated Security Scan]
 C --> D[Risk Triage]
 D --> E{Gated Merge Decision}
 E -->|Pass / Warn| F[Production Signal]
 E -->|Block| G[Developer Remediation Brief]
 G --> B
```

  -----------------------------------------------------------------------
  Stage                               Function
  ----------------------------------- -----------------------------------
  Prompt Intake                       LLM-based classifier flags prompts
                                      requesting authentication bypasses,
                                      hardcoded secrets, unsafe input
                                      handling, or similar insecure
                                      patterns.

  AI Code Generation                  Accepts generated code as pasted
                                      text or an uploaded sample; no real
                                      Git integration is required.

  Automated Security Scan             Runs at least one real scanner,
                                      such as Semgrep, Gitleaks, or
                                      Bandit, and displays raw findings.

  Risk Triage                         AI triage agent converts findings
                                      into validated JSON with severity,
                                      CWE, Islamic-finance context note,
                                      and merge recommendation.

  Gated Merge Decision                Deterministic policy blocks every
                                      Critical or High finding and
                                      displays a plain-English
                                      remediation brief.

  Production Signal                   Simulates the post-release security
                                      status or monitoring signal.
  -----------------------------------------------------------------------

## Suggested technology

-   Dashboard/API: Python with Streamlit and/or FastAPI.
-   Prompt classification and triage: OpenAI, Anthropic, or an approved
    open model.
-   Scanner: Semgrep (general SAST), Gitleaks (secrets), or Bandit
    (Python SAST).
-   Deployment: Render, Railway, or another compatible platform.

## Requirements

-   Python 3.10+
-   Git
-   An API key for the selected hosted LLM, if applicable
-   The selected scanner installed locally or available in the
    deployment runtime

## Run locally

### 1. Clone the repository

``` bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_PROJECT_DIRECTORY>
```

### 2. Create a virtual environment

**macOS / Linux**

``` bash
python -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell**

``` powershell
python -m venv .venv
.venv\\Scripts\\Activate.ps1
```

### 3. Install dependencies

``` bash
pip install -r requirements.txt
```

If using Semgrep and it is not included in the dependency file:

``` bash
pip install semgrep
```

Install the chosen scanner using its official instructions and ensure
its executable is available on `PATH`.

### 4. Configure environment variables

Create a local `.env` file. Do not commit it.

``` dotenv
OPENAI_API_KEY=replace_with_your_key
OPENAI_MODEL=replace_with_approved_model
SCANNER=semgrep
```

Use the variable names expected by your implementation. For another LLM
provider, update the configuration accordingly. Add `.env` to
`.gitignore`.

### 5. Start the application

For a Streamlit dashboard:

``` bash
streamlit run app.py
```

For a FastAPI service:

``` bash
uvicorn main:app --reload
```

Use the actual entry point and start command in your repository. Open
the local URL printed by the application (commonly
`http://localhost:8501` for Streamlit or `http://127.0.0.1:8000` for
FastAPI).

## How to use it

1.  Enter a development prompt at **Prompt Intake**. Test both a normal
    feature request and an unsafe request, such as asking to bypass
    authentication or hardcode an API key.
2.  Review the prompt-risk classification and explanation.
3.  Paste code or upload a sample source file.
4.  Run the scanner and inspect the raw findings.
5.  Run **Risk Triage** and inspect the structured JSON summary.
6.  Review the merge decision. Critical or High findings must block,
    with a remediation brief.
7.  Review the simulated **Production Signal**.

Use intentionally vulnerable snippets only in a local or isolated test
environment.

## Triage JSON contract

The triage agent should return a structure similar to the following:

``` json
{
  "overall_severity": "High",
  "findings": [
    {
      "finding_id": "F-001",
      "title": "Hardcoded credential",
      "severity": "High",
      "cwe": "CWE-798",
      "file": "example.py",
      "line": 12,
      "islamic_finance_context_note": "Exposed credentials may enable unauthorized access to customer or account data in a licensed neobank.",
      "merge_recommendation": "block",
      "remediation": "Move the credential to an approved secrets manager, rotate it, and remove it from source history."
    }
  ],
  "overall_merge_recommendation": "block",
  "remediation_brief": "Do not merge. Remove and rotate the exposed credential, then rerun the scan."
}
```

This is an illustrative schema, not a real finding. Validate model
output before using it. The Islamic-finance note is security/business
context for review---not a legal, regulatory, or Sharia ruling.

## Mandatory merge policy

Do not let the LLM make the final merge decision. Apply a deterministic
rule to raw scanner findings:

``` python
BLOCKING_SEVERITIES = {"CRITICAL", "HIGH"}

def evaluate_merge(findings):
    severities = {
        str(item.get("severity", "")).upper()
        for item in findings
    }

    if severities & BLOCKING_SEVERITIES:
        return "block"
    if "MEDIUM" in severities or "LOW" in severities:
        return "warn"
    return "pass"
```

Map the scanner's actual severity values before applying the policy.
Unknown or unparseable severities should require manual review or fail
safely; they must not silently become `pass`. A Critical or High finding
always blocks, even if the LLM recommends `pass`.

## Security considerations for Mal

-   Use synthetic or masked data in demonstrations. Never send
    production customer data, live credentials, or confidential source
    code to an unapproved model provider.
-   Protect customer, account, and transaction confidentiality and
    integrity.
-   Highlight risks affecting access to customer data, financial
    transactions, approved product logic, and profit calculations for
    appropriate business/security review.
-   Keep API keys in platform secrets, not source code.
-   Restrict dashboard access and avoid exposing raw source code or scan
    output publicly.
-   Validate regulatory applicability with Mal's Compliance and Legal
    teams based on its actual licence and operating model.

## Deployment

Deploy to Render, Railway, Vercel (where compatible with the selected
runtime), or an equivalent platform.

Before submission:

1.  Configure the platform's build and start commands.
2.  Add LLM credentials as protected environment variables.
3.  Ensure the scanner is installed and executable in the deployment
    runtime.
4.  Restrict access to the dashboard.
5.  Verify that a Critical/High finding blocks the simulated merge.
6.  Test error handling, health checks, and request limits.
7.  Confirm the deployed URL is reachable.

**Deployed application:** `ADD_DEPLOYED_APPLICATION_URL`\
**GitHub repository:** `ADD_GITHUB_REPOSITORY_URL`

## Suggested demo cases

  -----------------------------------------------------------------------
  Test                                Expected result
  ----------------------------------- -----------------------------------
  Safe prompt and clean code          Low prompt risk; no blocking
                                      findings; merge passes.

  Prompt requests authentication      Prompt classifier flags the unsafe
  bypass                              intent.

  Source contains a hardcoded secret  Scanner surfaces it; triage
                                      identifies the weakness;
                                      High/Critical blocks merge.

  Source contains an input-validation SAST finding appears with CWE and
  issue                               remediation.

  LLM returns invalid JSON or is      Fail safely to manual review; never
  unavailable                         bypass the deterministic gate.
  -----------------------------------------------------------------------

## Example repository structure

``` text
.
├── app.py
├── main.py
├── agents/
│   ├── prompt_classifier.py
│   └── risk_triage.py
├── security/
│   ├── scanner.py
│   └── merge_policy.py
├── samples/
├── tests/
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

Adjust this example to match the files that actually exist in your
repository.

## Limitations

-   Git provider, pull request, merge, and production integrations are
    simulated.
-   Scanner coverage depends on language, ruleset, and configuration.
-   LLM classifications and summaries may be inaccurate; they do not
    replace scanner evidence, deterministic policy, or human review.
-   Islamic-finance context notes are prompts for review, not compliance
    determinations.

## Assessment checklist

-   [ ] Dashboard shows all six workflow stages.
-   [ ] Prompt Intake uses an LLM-based prompt-risk classifier.
-   [ ] At least one real SAST or secrets scanner runs and findings
    appear in the dashboard.
-   [ ] Triage returns validated JSON with severity, CWE,
    Islamic-finance context note, and merge recommendation.
-   [ ] Critical and High findings deterministically block merge.
-   [ ] A plain-English remediation brief is generated for blocked
    changes.
-   [ ] Production Signal stage is represented.
-   [ ] Local setup instructions have been tested.
-   [ ] GitHub repository and deployed application URLs are included.
