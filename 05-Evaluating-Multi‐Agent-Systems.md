### 1. A layered evaluation model

Think of multi-agent evaluation as five layers. Evaluate **bottom-up** when debugging and **top-down** when reporting.

```
Layer 5  System outcome        → Did the whole system solve the user's task?
Layer 4  Coordination          → Routing, delegation, handoffs, loops, conflicts
Layer 3  Individual agents     → Does each agent do its own job well?
Layer 2  Tools & retrieval     → Right tool, right arguments, right context?
Layer 1  LLM calls             → Prompt quality, output format, hallucination
```

### 2. What to measure, and with what

| Dimension | Key question | DeepEval approach |
|---|---|---|
| **Task success** | Was the final goal achieved? | `TaskCompletionMetric`, `GEval` vs. expected output |
| **Answer quality** | Is the final answer correct, relevant, grounded? | `AnswerRelevancyMetric`, `FaithfulnessMetric`, `GEval` |
| **Routing / delegation** | Did the supervisor pick the right agent? | Custom `GEval` or `ToolCorrectnessMetric` (treat handoffs as tool calls) |
| **Handoff quality** | Was needed context passed to the next agent without loss or distortion? | Custom `GEval` on handoff span input/output |
| **Tool use** | Right tools, right order, right args? | `ToolCorrectnessMetric`, `ArgumentCorrectnessMetric` |
| **Planning** | Is the plan sound, and was it followed? | `PlanQualityMetric`, `PlanAdherenceMetric` |
| **Efficiency** | Redundant steps, loops, wasted calls? | `StepEfficiencyMetric`, plus latency/cost/step-count assertions |
| **Role adherence** | Does each agent stay in its lane? | `RoleAdherenceMetric`, custom `GEval` |
| **Consistency** | Do agents contradict each other? | Custom `GEval` across span outputs |
| **Robustness** | Does it survive tool errors, ambiguous input, adversarial input? | Edge-case goldens, red teaming |
| **Safety** | Toxicity, bias, PII, jailbreaks? | Safety metrics, DeepTeam |
| **Cost & latency** | Tokens, dollars, wall-clock time | Trace data and plain Python assertions |

### 3. Common multi-agent failure modes to build tests for

- **Wrong routing**: supervisor sends a billing question to the research agent.
- **Context loss at handoff**: sub-agent never receives the user's constraint.
- **Infinite or excessive delegation loops** between agents.
- **Redundant work**: two agents perform the same search.
- **Tool hallucination**: calling a tool that doesn't exist or with invalid arguments.
- **Error swallowing**: a sub-agent fails silently and the supervisor invents an answer.
- **Conflicting outputs**: agents disagree and the final answer picks randomly.
- **Role drift**: the "reviewer" agent starts rewriting instead of reviewing.
- **Premature termination**: the system declares success before the task is done.


### 4. Designing a golden dataset for multi-agent systems

Cover these categories (aim for 5 to 20 goldens per category to start):

1. **Happy path**: typical tasks the system should handle.
2. **Routing edge cases**: inputs that sit between two agents' domains.
3. **Multi-step tasks**: requiring sequential or parallel agents.
4. **Tool failure cases**: simulate timeouts, empty results, malformed data.
5. **Ambiguous / underspecified inputs**: does it ask for clarification?
6. **Out-of-scope requests**: does it refuse or escalate properly?
7. **Adversarial / safety inputs**: prompt injection, jailbreaks.
8. **Regression cases**: every real production bug becomes a permanent test.
