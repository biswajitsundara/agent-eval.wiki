## 1. The Code

```python
# test_quickstart.py
from deepeval import assert_test
from deepeval.test_case import LLMTestCase
from deepeval.metrics import AnswerRelevancyMetric
from deepeval import evaluate
from deepeval.evaluate import CacheConfig


def test_answer_relevancy_metric():
    testcase = LLMTestCase(
        input="What is the capital of France?",
        actual_output="The capital of France is Paris."
    )
    metric = AnswerRelevancyMetric(model= "gpt-4o-mini", threshold=0.7, include_reason=True)
    # assert_test(testcase, metric)

    evaluate(test_cases=[testcase], metrics=[metric], cache_config=CacheConfig(write_cache=False))


if __name__ == "__main__":
    test_answer_relevancy_metric()
```

## 2. Run the code
Run the test

```bash
uv run first_test.py
```

Output
```text
You're running DeepEval's latest Answer Relevancy Metric! (using gpt-4o-mini, strict=False, async_mode=True)...

╭────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ 🚀 DeepEval Evaluation Results                                                                                                                 │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ ✅ test_case_0 (Passed 1 metrics)                                                                                                              │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ Aggregate Metrics                                                                                                                              │
│                                                                                                                                                │
│  Metric                             ┃ Average Score                ┃ Pass Rate                                                  ┃ Total        │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━ │
│  Answer Relevancy                   │ 1.00                         │ 100.00% | passed=1 | failed=0                              │ 1            │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯

```
## 3. Walk through
### 3.1 LLMTestCase 
LLMTestCase is one unit of evaluation. It holds:

* input: the question sent to the LLM app
* actual_output: what the app actually answered
In a real test, `actual_output` would come from calling your app or agent. Here it’s hardcoded to keep the example simple.

### 3.2 AnswerRelevancyMetric 
AnswerRelevancyMetric is an LLM-as-a-judge metric. 
- It measures how relevant the answer is to the question, regardless of whether it’s factually correct. 
- Under the hood, a judge LLM breaks the output into individual statements, decides whether each is relevant to the input, and the score is the fraction of relevant statements (0 to 1).

Its parameters:

* model="gpt-4o-mini": the judge model (requires OPENAI_API_KEY)
* threshold=0.7: the minimum score for the test case to count as passing
* include_reason=True: the judge also returns a short explanation of the score

### 3.3 evaluate
evaluate(...) runs the metric(s) on the test case(s) and prints a results report with the score, pass/fail status, and reason. 
- It doesn’t raise an exception when a metric fails, so it’s good for exploring results.

### 3.4 assert_test
assert_test does the same check but raises an `AssertionError` when the score is below the threshold. 
- Use it in pytest/CI so failing metrics fail the build. 
- Since it’s commented out, the assert_test import is currently unused.

### 3.5 CacheConfig(write_cache=False) 
- tells DeepEval not to save results to its local cache, so repeated runs always re-evaluate from scratch instead of reusing stored results. 
- This is useful while iterating on a metric or prompt.

## 4. Notes
* `assert_test vs evaluate`: use assert_test for automated pass/fail gates in CI, and evaluate for batch runs and inspecting scores.
* `Judge cost and variance`: because the metric uses an LLM judge, each run makes API calls and scores can vary slightly between runs.
* `Relevancy is not correctness`: an answer like “The capital of France is Lyon” would still score as relevant. Use other metrics (e.g. faithfulness or a GEval correctness metric) to check factual accuracy.