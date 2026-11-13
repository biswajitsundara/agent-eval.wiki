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