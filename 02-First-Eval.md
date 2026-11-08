## 1. The Code

```python
# test_quickstart.py
from deepeval import assert_test
from deepeval.test_case import LLMTestCase
from deepeval.metrics import AnswerRelevancyMetric

def test_answer_relevancy():
    test_case = LLMTestCase(
        input="What is your refund policy?",
        actual_output="You can return any item within 30 days for a full refund.",
    )
    metric = AnswerRelevancyMetric(threshold=0.7, include_reason=True)
    assert_test(test_case, [metric])
```

## 2. Run the code
Run it like a pytest suite:

```bash
deepeval test run test_quickstart.py
```

Or run without pytest:

```python
from deepeval import evaluate
evaluate(test_cases=[test_case], metrics=[AnswerRelevancyMetric(threshold=0.7)])
```