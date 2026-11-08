### 1. LLMTestCase

The atomic unit for single-turn evaluation.

```python
from deepeval.test_case import LLMTestCase, ToolCall

test_case = LLMTestCase(
    input="Book me a flight to Paris next Friday",
    actual_output="I've booked flight AF123 for Friday at 9:00.",
    expected_output="A confirmed flight to Paris on the upcoming Friday.",   # optional
    context=["Company policy: economy class only."],                        # ground-truth context
    retrieval_context=["...docs your retriever returned..."],               # what RAG retrieved
    tools_called=[ToolCall(name="search_flights"), ToolCall(name="book_flight")],
    expected_tools=[ToolCall(name="search_flights"), ToolCall(name="book_flight")],
)
```

| Field | Used by metrics such as |
|---|---|
| `input`, `actual_output` | almost all |
| `expected_output` | G-Eval (if referenced), Contextual Recall/Precision |
| `context` | Hallucination |
| `retrieval_context` | Faithfulness, Contextual Precision/Recall/Relevancy |
| `tools_called` / `expected_tools` | Tool Correctness, Argument Correctness |


### 2 ConversationalTestCase (multi-turn)

```python
from deepeval.test_case import ConversationalTestCase, Turn

convo = ConversationalTestCase(
    turns=[
        Turn(role="user", content="Hi, I need to change my order."),
        Turn(role="assistant", content="Sure! What's your order number?"),
        Turn(role="user", content="#48213"),
        Turn(role="assistant", content="Got it. What would you like to change?"),
    ]
)
```


### 3 Metric configuration (common parameters)

| Parameter | Meaning |
|---|---|
| `threshold` | Pass/fail cutoff (default usually 0.5) |
| `model` | Judge model (string or custom `DeepEvalBaseLLM`) |
| `include_reason` | Return an explanation for the score |
| `strict_mode` | Binary scoring (1 or 0): pass only if the score meets the threshold exactly |
| `async_mode` | Run judge calls concurrently |
| `verbose_mode` | Print intermediate judge steps (great for debugging) |


### 4 Running evals

```bash
deepeval test run tests/                 # run a pytest-style suite
deepeval test run tests/ -n 4            # parallelize
deepeval test run tests/ -c              # use cache
deepeval test run tests/ -i              # ignore errors, continue
deepeval test run tests/ -v              # verbose
```