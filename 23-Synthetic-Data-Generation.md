DeepEval includes a Synthesizer that generates evaluation datasets with an LLM, so you don’t have to write the testcases manually
- Instead of manually creating questions and golden answers, you point it at your documents and it produces them. 
- This helps with the “requires a golden dataset” problem from the earlier metrics.

## 1. What it produces
It generates Goldens, which are test case templates with no `actual_output` yet
* input: the synthetic question or prompt
* expected_output: the ideal answer (the reference the metrics need)
* context: the source text the question was built from

You then run your RAG app on each golden’s `input` to get `actual_output` and `retrieval_context`, turn them into LLMTestCases, and evaluate.

## 2. Basic Example
* `generate_goldens_from_docs` is the most common method for RAG evaluation, since it generates questions grounded in your own documents.
* document_paths accepts a list, so you can pass multiple documents (for example .txt, .pdf, .docx).
* It loads and chunks the documents, groups related chunks into contexts, and generates a golden for each context with an input (the question), an expected_output (the reference answer), and the context it was built from.
* Goldens don’t contain an actual_output. You run your RAG app on each golden’s input and use its response to fill actual_output (and retrieval_context) when building an LLMTestCase.
```python
from deepeval.synthesizer import Synthesizer
from dotenv import load_dotenv
load_dotenv()  

synthesizer = Synthesizer()

goldens = synthesizer.generate_goldens_from_docs(
    document_paths=["faq.txt"],
)

synthesizer.save_as(file_type="json", directory="./synthetic_data")
```