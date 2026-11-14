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
## 3. Supported Methods
Supported document types include <code dir="ltr">.txt</code>, <code dir="ltr">.docx</code>, and <code dir="ltr">.pdf</code>.</p>
Method | Use when
-- | --
generate_goldens_from_docs | You have source documents (most common for RAG)
generate_goldens_from_contexts | You’ve already chunked and selected contexts yourself
generate_goldens_from_scratch | You have no documents, only a description of the task or domain
generate_goldens_from_goldens | You have a few real goldens and want to expand them

## 3. Limitations and cautions
* Quality depends on the generator LLM. Weak models produce shallow or wrong questions and golden answers.
* Synthetic is not the same as real. Generated questions often sound cleaner than real user queries. Mix in real production queries where you can.
* Golden answers can be wrong. A wrong expected_output corrupts Contextual Precision and Recall scores, as noted earlier, so spot-check a sample by hand.
* Coverage bias. Questions come from your documents, so they won’t cover topics your documents miss, which are exactly the gaps users might hit.
* Cost. Each golden involves several LLM calls (generation, filtration, evolution).

## 4. Best Practices
* Start with a small batch (20 to 50 goldens), review them manually, then scale up.
* Use evolutions to get a mix of easy and hard questions.
* Keep a separate hand-written set as a sanity check against synthetic-only evaluation.

## 5. With Agent
```python
from dotenv import load_dotenv
from deepeval import evaluate
from deepeval.dataset import EvaluationDataset
from deepeval.metrics import AnswerRelevancyMetric
from deepeval.synthesizer import Synthesizer
from deepeval.test_case import LLMTestCase
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

load_dotenv()

# 1. Generate goldens
synthesizer = Synthesizer()
goldens = synthesizer.generate_goldens_from_docs(
    document_paths=["faq.txt"],
    include_expected_output=True,
    max_goldens_per_context=2,
)

# Optional: save to disk for reuse
synthesizer.save_as(
    file_type="json",
    directory="./synthetic_data",
    file_name="synthetic_data",
)

# 2. Wrap in a dataset (no reload needed)
dataset = EvaluationDataset(goldens=goldens)


# 3. LangChain chain: prompt -> model -> string
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful shoe store support assistant. Be concise."),
    ("human", "{question}"),
])
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)
chain = prompt | llm | StrOutputParser()

# 4. Turn goldens into test cases
test_cases = []
for golden in dataset.goldens:
    test_cases.append(
        LLMTestCase(
            input=golden.input,
            actual_output=chain.invoke({"question": golden.input}),
            expected_output=golden.expected_output,
        )
    )

# 4b. Peek at what you're evaluating
for tc in test_cases[:3]:
    print("Q:", tc.input)
    print("A:", tc.actual_output)
    print("-" * 40)

# 5. Evaluate with one metric
metric = AnswerRelevancyMetric(threshold=0.7, include_reason=True)
evaluate(test_cases, [metric])
```