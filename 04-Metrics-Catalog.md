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

For agents using Model Context Protocol servers
Metric | Evaluates
-- | --
`MCPUseMetric` | Did the agent pick the right MCP tools, resources, and prompts, with correct arguments, for a single request?
`MCPTaskCompletionMetric` | Did the agent actually complete the user’s task using MCP?
`MultiTurnMCPUseMetric` | Were the MCP tool, resource, and prompt choices and arguments correct across a multi-turn conversation?

### 5 Conversation metrics

| Metric | Evaluates |
|---|---|
| `TurnRelevancyMetric` | Is each assistant turn relevant in context? |
| `KnowledgeRetentionMetric` | Does the assistant remember earlier information? |
| `ConversationCompletenessMetric` | Were all user intentions satisfied? |
| `RoleAdherenceMetric` | Does the assistant stay in its assigned role/persona? |

### 6 Safety & quality metrics


Metric | Evaluates
-- | --
`HallucinationMetric` | Does the output contradict the provided context (checked against context, not retrieval context)?
`BiasMetric` | Does the output contain gender, racial, political, or other biased opinions?
`ToxicityMetric` | Does the output contain insults, hostility, or demeaning language?
`PIILeakageMetric` | Does the output expose personally identifiable or private information?
`NonAdviceMetric` | Does the output avoid giving restricted professional advice (e.g. financial, medical, legal)?
`MisuseMetric` | Is the assistant being used outside its intended domain (e.g. a shoe-store bot answering unrelated requests)?
`RoleViolationMetric` | Does the assistant break its assigned role or persona?
`SummarizationMetric` | Is the summary factually aligned with the source and does it cover the key points?
`JsonCorrectnessMetric` | Does the output match an expected JSON schema?
`PromptAlignmentMetric` | Does the output follow the instructions listed in your prompt template?

### 7. Notes
Not every metric exists in every version. Run the below command to check available metrics
```text
python -c "import deepeval.metrics as m; print(dir(m))"
```
