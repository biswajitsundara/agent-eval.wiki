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