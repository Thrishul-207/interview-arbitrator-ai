# Interview Arbitrator AI – Card Dispute Agent
### From Demo to Production-Ready AI Agent

An AI-powered card dispute handling system designed for a retail banking environment. This project demonstrates how an AI agent can understand customer complaints, investigate card transactions, apply banking policies, and manage dispute cases while maintaining security, authorization, and human oversight.

The project focuses on building an AI agent that does more than just respond to customer queries. It follows a controlled workflow, interacts with banking tools, validates customer requests, and performs authorized actions.

**Problem Statement**

Design an AI agent that can handle card transaction disputes for a retail bank.

For this project, I have used **Nilgiri Bank**, a fictional banking institution. All customers, card details, and transactions are synthetic. The dispute policy provided in `data/policy/` is a simplified teaching policy and does not represent the actual Reserve Bank of India's regulations.

## What Does This Agent Do?

When a customer reports an incorrect or suspicious card transaction, the agent follows a structured process:

1. **Customer Identification:** Identifies the customer using their authenticated session instead of asking them to provide their identity again.
2. **Transaction Retrieval:** Fetches recent masked card transactions and identifies the transaction being disputed.
3. **Dispute Classification:** Determines whether the complaint is related to fraud, a merchant dispute, or a processing error.
4. **Policy Validation:** Retrieves the applicable banking policy and checks the relevant clauses before deciding on an action.
5. **Action Recommendation:** Proposes the appropriate action. Card blocking is performed only for confirmed fraud cases.
6. **Customer Verification:** Requests a one-time password (OTP) before proceeding with the authorized operation.
7. **Officer Approval:** Requires approval from a bank officer for disputes involving ₹25,000 or more.
8. **Case Creation:** Creates the dispute case, records the audit trail, and generates a unique case reference.
9. **Human Handover:** Transfers the case to a human officer with a written summary whenever the agent encounters uncertainty or a system failure.

The objective is to ensure that important banking operations are controlled by application logic rather than relying entirely on an LLM's decisions.

## Getting Started

### Prerequisites

- Python
- Git
- uv package manager (recommended)

### Installation

Clone the repository and navigate into the project directory:

```bash
git clone https://github.com/Thrishul-207/interview-arbitrator-ai.git

cd interview-arbitrator-ai
```

Install the project dependencies:

```bash
uv sync
```

### Run Tests

Execute the automated test suite:

```bash
uv run pytest
```

Expected result: 23 tests.

### Run Evaluation

Run the evaluation suite to validate the agent's behaviour:

```bash
uv run python -m evals.run_evals
```

Expected result: 17 golden test cases.

### Launch the Application

Start the Streamlit application:

```bash
uv run streamlit run app/ui.py
```

The application will be available at:

`http://localhost:8501`

### Running Without uv

Alternatively, create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the environment and install the dependencies:

```bash
pip install -r requirements.txt
```

You can then execute the same commands without the `uv run` prefix.

## Model Configuration

The project supports an offline mode and an LLM-powered mode.

**Offline Mode (Default)**

The default `MODEL=offline` configuration uses a small set of keyword-based rules instead of an external language model.

This makes it possible to run and test the complete agent workflow without requiring an API key. The offline implementation is primarily intended for exercising the agent graph and is not a replacement for a production language model.

**LLM-Powered Mode**

To enable the actual language model:

1. Copy the example environment file.
2. Configure the required model provider.
3. Add the corresponding API key.
4. Run the model connectivity test.

```bash
cp .env.example .env
```

After configuring the environment variables:

```bash
uv run python scripts/smoke_llm.py
```

This performs two small model calls to verify that the configuration is working.

## Project Architecture: Eight Important Design Areas

The project covers eight important areas involved in designing and developing a reliable AI agent.

| Step | Design Area | Implementation |
|---|---|---|
| 1 | Requirements and Scope | `README.md`, `evals/golden.jsonl` |
| 2 | Agent Architecture | `agent/graph.py` |
| 3 | Tools and Data Integration | `bank_tools/tools.py`, `mcp_server/server.py` |
| 4 | Memory and State Management | SQLite checkpointer in `agent/graph.py` |
| 5 | Security and Safety | `bank_tools/tools.py`, OTP and officer approval |
| 6 | Evaluation and Testing | `evals/run_evals.py` |
| 7 | Cost and Scalability | `agent/config.py`, `demos/runaway_loop.py` |
| 8 | Error and Failure Handling | Retry logic and idempotency in `bank/services.py` |

### 1. Requirements and Scope

The first step is identifying what the agent should handle and, more importantly, what it should never do.

The requirements define the boundaries of the agent, including customer verification, dispute classification, transaction validation, authorization, and case creation.

The golden evaluation dataset also helps define the expected behaviour.

### 2. Agent Architecture

The project uses a fixed graph-based workflow instead of allowing the LLM to independently control the entire process.

The graph is implemented in `agent/graph.py`.

The language model is used in only two stages:

- **Understand:** Interprets the customer's complaint and produces a structured assessment.
- **Respond:** Generates a natural-language response for the customer.

The remaining operations are handled through application logic and predefined workflow conditions.

This approach provides better control over the agent's behaviour.

### 3. Tools and Data Integration

The agent interacts with the mock banking system through dedicated tools.

These tools handle operations such as retrieving transactions, checking policies, validating OTPs, and creating dispute cases.

The same six tools are also exposed through the Model Context Protocol (MCP), allowing the agent to interact with external tool interfaces.

### 4. Memory and State Management

The project uses a SQLite-based checkpointer to preserve the conversation state.

This allows the agent to continue its workflow across multiple interactions and pauses, including situations where it is waiting for customer verification or bank officer approval.

### 5. Security and Safety

Security is one of the most important aspects of a banking AI agent.

The following safeguards are implemented:

- **Identity Protection:** Tools receive a session token instead of directly accepting a customer ID.
- **OTP Verification:** Sensitive operations require successful customer verification.
- **Officer Authorization:** High-value disputes require additional approval.
- **Prompt Injection Protection:** Merchant transaction descriptions are treated as untrusted data.
- **Transaction Validation:** The agent's proposed classification is checked against actual banking data.
- **Controlled Execution:** The LLM cannot independently execute sensitive banking operations.

For example, a duplicate-charge complaint must have a matching second transaction before it can be classified as a duplicate transaction. Similarly, a fraud claim is rejected if the customer confirms making the purchase.

### 6. Evaluation and Testing

The project includes an automated evaluation framework to check whether the agent behaves correctly.

Instead of evaluating only the quality of generated responses, the evaluation process checks actual outcomes.

The test cases validate:

- Card status.
- Number of dispute cases created.
- Applied policy clauses.
- Audit trail records.
- Expected agent behaviour.

The evaluation suite contains 17 golden test cases and acts as a release gate before accepting changes.

### 7. Cost and Scalability

AI agents can sometimes enter unnecessary loops or make excessive model calls.

To address this, the project implements execution budgets in `agent/config.py`.

It also includes a runaway-loop demonstration in `demos/runaway_loop.py` to illustrate the importance of controlling agent execution and managing costs.

### 8. Failure Handling

Banking operations must remain reliable even when external services fail.

The project implements retry mechanisms and idempotency to handle failures during write operations.

Each write operation uses a unique key generated from the conversation and transaction identifiers.

If an operation is retried after a timeout or lost response, the system returns the original result instead of creating another dispute case.

This prevents duplicate case creation.

## Project Structure

```text
interview-arbitrator-ai/
│
├── agent/
│   ├── graph.py
│   ├── llm.py
│   ├── toolbox.py
│   └── config.py
│
├── bank/
│   ├── store.py
│   └── services.py
│
├── bank_tools/
│   └── tools.py
│
├── mcp_server/
│   └── server.py
│
├── app/
│   ├── service.py
│   ├── ui.py
│   └── api.py
│
├── naive/
│   └── v0 agent implementation
│
├── evals/
│   ├── golden.jsonl
│   └── run_evals.py
│
├── demos/
│   ├── DEMO_SCRIPT.md
│   └── runaway_loop.py
│
├── tests/
│
├── data/
│   └── synthetic customers, transactions and policy
│
├── .env.example
├── requirements.txt
└── README.md
```

## Additional Execution Options

### Using MCP Transport

The agent can communicate with its tools through the MCP server instead of calling them directly.

Set the following environment variable:

```bash
TOOL_TRANSPORT=mcp
```

### Running the FastAPI Application

Start the API server using:

```bash
uv run uvicorn app.api:app
```

API documentation will be available at:

`http://localhost:8000/docs`

### Testing the Evaluation Release Gate

To demonstrate how the evaluation system blocks an incorrect implementation:

```bash
NAIVE_PLAN=1 uv run python -m evals.run_evals
```

### Simulating Banking System Failures

The Streamlit application's sidebar includes a **Break the bank** option.

This feature injects faults into the banking write path to demonstrate how the system handles failures and recovers safely.

## Deployment

The project includes a `render.yaml` configuration for deployment on Render.

It defines a web service that runs the Streamlit application.

The free hosting plan does not provide persistent disk storage. As a result, application data may reset when the service restarts. This is acceptable for demonstration and testing purposes.

## Testing and Validation

The following testing results are documented for this project:

**Tested:**
- 23 automated tests on Linux.
- 22 tests also verified on Windows.
- MCP tool communication.
- FastAPI integration.
- Streamlit UI.
- 17 golden evaluation cases.
- Offline model execution.
- Anthropic `claude-sonnet-5-5` model execution (12 December 2026).

**Not Tested:**
- Other LLM providers.
- LangSmith tracing.
- MCP transport deployment on Render.
- Consistent behaviour of the naive agent, which depends on the selected language model.

## Key Takeaways

This project demonstrates how to move beyond a basic LLM chatbot and develop a structured AI agent that can interact with external systems while maintaining control over sensitive operations.

The major concepts explored include:

- Graph-based AI agent architecture.
- Tool calling and MCP integration.
- LLM-based structured assessment.
- State management and conversational persistence.
- Prompt injection protection.
- Human-in-the-loop authorization.
- Automated evaluation and testing.
- Retry mechanisms and idempotent operations.
- Cost control and failure recovery.

**The main design principle:** The LLM understands and recommends, while the application validates, authorizes, and executes.

This separation is particularly important when developing AI agents for banking and other environments where reliability, security, and accountability matter.
