Faithfulness is a RAG generator metric. 
- It checks whether the `actual_output` is factually consistent with the retrieval_context. 
- It asks: “Is everything the model said supported by the documents it was given, or did it make things up?” 
- It is DeepEval’s main hallucination check for RAG.

## 1. How it’s calculated
- An LLM judge extracts all the claims from the actual_output.
- For each claim, it checks the claim against the retrieval_context and gives a verdict: “yes” (supported), “no” (contradicts the context), or “idk” (not supported, but not contradicted). DeepEval counts “idk” as faithful.
- The score is a simple ratio: 
```text
Score = (truthful claims) / (total claims in actual output)
```
- A claim is truthful if it doesn’t contradict the retrieval context. 
- Note the comparison is against the retrieved chunks, not against the real world or an expected answer. 
- So it needs input, actual_output, and retrieval_context, but no expected_output.

## 2. Basic Example
```python
from deepeval import evaluate
from deepeval.metrics import FaithfulnessMetric
from deepeval.test_case import LLMTestCase
from dotenv import load_dotenv

load_dotenv()

metric = FaithfulnessMetric(
    threshold=0.7,
    model="gpt-4o-mini",
    include_reason=True,
)

good_test_case = LLMTestCase(
    input="What if these shoes don't fit?",
    actual_output="You can return them within 30 days for a full refund.",
    retrieval_context=[
        "All customers are eligible for a 30 day full refund at no extra cost.",
    ],
)

bad_test_case = LLMTestCase(
    input="What if these shoes don't fit?",
    actual_output="You can return them within 90 days for a full refund.",
    retrieval_context=[
        "All customers are eligible for a 30 day full refund at no extra cost.",
    ],
)

evaluate([good_test_case, bad_test_case], [metric])
```
## 3. Key Points
* Catches: hallucinations, contradictions of the retrieved text, and invented details.
* Doesn’t catch an irrelevant answer. A response can be fully faithful to the context and still not answer the question. Use Answer Relevancy for that.
* Doesn’t catch bad retrieval. If the retrieved chunk is outdated or wrong, a faithful answer repeats the error and still scores 1.0. This is the stale-chunk problem from earlier.
* Unsupported claims can slip through. Because “idk” counts as faithful, a claim that the context neither supports nor contradicts (for example, “Returns are processed within 2 hours”) may not be penalized. Faithfulness is strongest at catching contradictions.
* Judge variance: claim extraction and verdicts come from an LLM, so borderline claims can flip between runs.

## 4. With Agent
```python
import sys

from pathlib import Path
from deepeval.contextvars import get_current_golden
from deepeval.dataset import Golden
from deepeval.dataset import Golden, EvaluationDataset
from deepeval.metrics import (
    ContextualPrecisionMetric,
    FaithfulnessMetric,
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
faithfulnessMetric = FaithfulnessMetric(threshold=0.7, model="gpt-4o-mini")

for golden in dataset.evals_iterator(metrics=[precisionMetric, faithfulnessMetric]):
    rag_support_agent(golden.input)
```

## 5. Full RAG metric picture

Metric | Component | Checks
-- | -- | --
Contextual Precision | Retriever | Relevant chunks ranked first?
Contextual Recall | Retriever | Needed info retrieved?
Contextual Relevancy | Retriever | How much retrieved context is relevant?
Answer Relevancy | Generator | Does the answer address the question?
Faithfulness | Generator | Is the answer grounded in the retrieved context?
