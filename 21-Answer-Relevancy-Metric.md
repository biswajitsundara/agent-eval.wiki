Answer Relevancy is a RAG generator metric. 
- It checks whether the `actual_output` actually addresses the input, regardless of whether the answer is factually correct or grounded in the retrieved context. 
- It asks: “Did the model answer the question that was asked, without rambling off-topic?”

## 1. How it’s calculated
- An LLM judge breaks the `actual_output` into individual statements.
- For each statement, it gives a verdict on whether the statement is relevant to the input. DeepEval’s verdicts are “yes”, “no”, or “idk”. 
- The “idk” verdict covers statements that are not directly relevant but are supporting context or tangents that don’t clearly go against the question, and these are counted as relevant.
- The score is a simple ratio: 
```text
Score = (relevant statements) / (total statements in actual output)
```

## 2. Basic Example
```python
from deepeval import evaluate
from deepeval.metrics import AnswerRelevancyMetric
from deepeval.test_case import LLMTestCase
from dotenv import load_dotenv

load_dotenv()  

metric = AnswerRelevancyMetric(
    threshold=0.7,
    model="gpt-4o-mini",
    include_reason=True,
)

good_case = LLMTestCase(
    input="What if these shoes don't fit?",
    actual_output="You can return them within 30 days for a full refund.",
)

bad_case = LLMTestCase(
    input="What if these shoes don't fit?",
    actual_output="You can return them within 30 days. Our shoes are made from recycled materials. We were founded in 1998 and have stores in 12 countries.",
)

evaluate([good_case, bad_case], [metric])
```

## 3. With real agent
```python
import sys

from pathlib import Path
from deepeval.contextvars import get_current_golden
from deepeval.dataset import Golden
from deepeval.dataset import Golden, EvaluationDataset
from deepeval.metrics import (
    ContextualPrecisionMetric,
    AnswerRelevancyMetric
)
from deepeval.tracing import observe, update_current_trace

project_root = Path(__file__).resolve().parents[3] 
sys.path.insert(0, str(project_root))

from src.agents.ragagents.rag_agent import rag_support_agent as _rag_support_agent


@observe(name="rag_support_agent")
def rag_support_agent(user_input: str) -> str:
    golden = get_current_golden()
    if golden:
        if golden.expected_output:
            update_current_trace(expected_output=golden.expected_output)
    return _rag_support_agent(user_input)


dataset = EvaluationDataset(
    goldens=[
        Golden(
            input="What is the return policy for electronics?",
            expected_output=(
                "Electronics can be returned within 15 days of delivery if unopened "
                "and in original packaging. Refunds take 5–7 business days."
            ),
        ),
        Golden(
            input="How long does express shipping take and what does it cost?",
            expected_output=(
                "Express shipping takes 1–2 business days and costs $15. "
                "Orders placed before 2 PM are dispatched the same day."
            ),
        ),
    ]
)

precisionMetric = ContextualPrecisionMetric(threshold=0.7, model="gpt-4o-mini")
answerRelevancyMetric = AnswerRelevancyMetric(threshold=0.7, model="gpt-4o-mini")

for golden in dataset.evals_iterator(metrics=[precisionMetric, answerRelevancyMetric]):
    rag_support_agent(golden.input)
```
- We can create custom metric using GEvals for RAG traces also.