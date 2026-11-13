DeepEval includes a Synthesizer that generates evaluation datasets with an LLM, so you don’t have to write the testcases manually
- Instead of manually creating questions and golden answers, you point it at your documents and it produces them. 
- This helps with the “requires a golden dataset” problem from the earlier metrics.

## 1. What it produces
It generates Goldens, which are test case templates with no actual_output yet
* input: the synthetic question or prompt
* expected_output: the ideal answer (the reference the metrics need)
* context: the source text the question was built from

You then run your RAG app on each golden’s input to get actual_output and retrieval_context, turn them into LLMTestCases, and evaluate.

