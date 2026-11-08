## 1. Why Evals Matter

LLM outputs are non-deterministic, so traditional unit tests (`assert output == expected`) don't work. Evals give you:

- **Confidence** that a change (new prompt, model, tool, agent) didn't break anything.
- **Measurement** instead of vibes: "answer relevancy went from 0.71 to 0.86."
- **Fast iteration**: compare prompt/model/architecture variants objectively.
- **Production safety**: catch hallucinations, unsafe outputs, and tool misuse before users do.

**Multi-agent systems make this harder.** Failures can originate anywhere: a bad routing decision, a wrong tool call, a lost piece of context during handoff, an infinite delegation loop, or a final answer that looks fine but was reached inefficiently. You need to evaluate both **the outcome** and **the process**.


## 2. Core Concepts

| Concept | Meaning |
|---|---|
| **Eval** | A repeatable test that scores your AI system's behavior |
| **Test case** | A single interaction (input, output, context, tools called, etc.) |
| **Golden** | A test input (optionally with expected output) *before* your app has run on it |
| **Metric** | A scoring function (often LLM-as-a-judge) that returns a score 0 to 1, plus a reason |
| **Threshold** | The minimum score for a metric to "pass" |
| **LLM-as-a-judge** | Using an LLM to grade outputs against criteria |
| **End-to-end eval** | Treat the whole system as a black box: input in, output out |
| **Component-level eval** | Evaluate individual agents, tools, retrievers or LLM calls inside a trace |
| **Trace / Span** | A recorded execution tree. Each agent, tool or LLM call is a span |
| **Benchmark vs. Eval** | Benchmarks test models generally; evals test *your* application on *your* data |


### Two evaluation modes in DeepEval

1. **End-to-end**: score the final output (or whole trace) of your app.
2. **Component-level**: attach metrics to specific spans (e.g. the retriever, a sub-agent, a tool) using tracing.



## 3. Installation & Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
uv add deepeval
```

### Configure the judge model

By default DeepEval uses OpenAI models as the judge for LLM-based metrics:

```bash
export OPENAI_API_KEY="sk-..."
```

Alternatives (via CLI helpers; check `deepeval --help` for your version):

```bash
deepeval set-azure-openai --openai-endpoint=... --openai-api-key=... --deployment-name=... --openai-api-version=...
deepeval set-ollama llama3.1:8b       # local judge
deepeval set-gemini --model-name=gemini-2.0-flash --google-api-key=...
```

### (Optional) Confident AI platform

Confident AI is DeepEval's hosted platform for dashboards, dataset management, tracing and regression comparison:

```bash
deepeval login          # paste your Confident AI API key
```

DeepEval works fully **without** logging in. The platform is optional.

### Useful environment variables

| Variable | Purpose |
|---|---|
| `OPENAI_API_KEY` | Judge model (default) |
| `CONFIDENT_API_KEY` | Confident AI platform |
| `DEEPEVAL_RESULTS_FOLDER` | Save results locally |
| `DEEPEVAL_TELEMETRY_OPT_OUT=YES` | Disable anonymous telemetry |

