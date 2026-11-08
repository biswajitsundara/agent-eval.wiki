### 1. Generic / custom criteria

| Metric | Use for |
|---|---|
| `GEval` | Any custom, criteria-based judgement (tone, correctness, handoff quality...) |
| `DAGMetric` | Deterministic, decision-tree style judging when you need predictable scoring |
| `ArenaGEval` | Pairwise "which output is better?" comparisons between variants |
| `ConversationalGEval` | G-Eval over multi-turn conversations |

```python
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCaseParams

correctness = GEval(
    name="Correctness",
    criteria="Determine whether the actual output is factually consistent with the expected output.",
    evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT, LLMTestCaseParams.EXPECTED_OUTPUT],
    threshold=0.7,
)
```

### 2 RAG metrics

| Metric | Question it answers |
|---|---|
| `AnswerRelevancyMetric` | Is the answer relevant to the question? |
| `FaithfulnessMetric` | Is the answer grounded in the retrieved context? |
| `ContextualPrecisionMetric` | Are the relevant chunks ranked highest? |
| `ContextualRecallMetric` | Did retrieval fetch everything needed? |
| `ContextualRelevancyMetric` | How much of the retrieved context is relevant? |

### 3 Agent metrics

| Metric | Evaluates |
|---|---|
| `TaskCompletionMetric` | Did the agent actually accomplish the task (judged from the trace)? |
| `ToolCorrectnessMetric` | Were the right tools called (vs. expected)? |
| `ArgumentCorrectnessMetric` | Were tool arguments correct? |
| `PlanQualityMetric` | Is the generated plan logical and complete? |
| `PlanAdherenceMetric` | Did the agent follow its own plan? |
| `StepEfficiencyMetric` | Did the agent avoid redundant or unnecessary steps? |


### 4 MCP metrics

For agents using Model Context Protocol servers: `MCPUseMetric`, `MCPTaskCompletionMetric`, `MultiTurnMCPUseMetric`.

### 5 Conversation metrics

| Metric | Evaluates |
|---|---|
| `TurnRelevancyMetric` | Is each assistant turn relevant in context? |
| `KnowledgeRetentionMetric` | Does the assistant remember earlier information? |
| `ConversationCompletenessMetric` | Were all user intentions satisfied? |
| `RoleAdherenceMetric` | Does the assistant stay in its assigned role/persona? |

### 6 Safety & quality metrics

`HallucinationMetric`, `BiasMetric`, `ToxicityMetric`, `PIILeakageMetric`, `NonAdviceMetric`, `MisuseMetric`, `RoleViolationMetric`, `SummarizationMetric`, `JsonCorrectnessMetric`, `PromptAlignmentMetric`.

> Not every metric exists in every version. Run `python -c "import deepeval.metrics as m; print(dir(m))"` to see what you have.
