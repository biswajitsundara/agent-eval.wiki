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

# we can specify the model also Synthesizer(model="gpt-4o-mini")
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
## 6. Synthesizer config
* We can pass configuration objects to the Synthesizer to control how goldens are generated: `StylingConfig` (scenario, task, input and output format), `FiltrationConfig` (quality filtering), and `EvolutionConfig` (question complexity).
* Here we use `generate_goldens_from_scratch`, so there are no source documents. The LLM generates inputs and expected outputs from the styling description and its own general knowledge.
* This is useful for quickly testing general chat behavior, such as tone, relevancy, safety, and bias, when you don’t have documents or real queries yet. Because the expected outputs aren’t grounded in your real data, it’s not suited for checking factual correctness against your own content.
```python
from dotenv import load_dotenv
from deepeval.synthesizer import Synthesizer, Evolution
from deepeval.synthesizer.config import (
    FiltrationConfig,
    EvolutionConfig,
    StylingConfig,
)

load_dotenv()

# Quality filter: drop weak synthetic inputs
filtration_config = FiltrationConfig(
    synthetic_input_quality_threshold=0.6,   # 0 to 1, higher = stricter
    max_quality_retries=3,                   # retries before giving up on an input
)

# Evolution: make questions harder
evolution_config = EvolutionConfig(
    num_evolutions=2,                        # how many times each input is rewritten
    evolutions={
        Evolution.REASONING: 0.4,
        Evolution.COMPARATIVE: 0.3,
        Evolution.CONCRETIZING: 0.3,         # weights should sum to 1
    },
)

# Styling: steer the persona, task, and format
styling_config = StylingConfig(
    scenario="Customers chatting with a shoe store's support assistant.",
    task="Answer questions about returns, shipping, sizing, and orders.",
    input_format="Short, natural questions typed into a chat box.",
    expected_output_format="A concise answer in 1 to 3 sentences.",
)

synthesizer = Synthesizer(
    filtration_config=filtration_config,
    evolution_config=evolution_config,
    styling_config=styling_config,
)

goldens = synthesizer.generate_goldens_from_scratch(num_goldens=5)

for g in goldens:
    print("INPUT:   ", g.input)
    print("EXPECTED:", g.expected_output)
    print("-" * 40)
```
## 7. ContextConstructionConfig
- This one controls how `generate_goldens_from_docs` chunks your file and groups chunks into contexts. 
- It needs the chromadb and LangChain packages.
```python
from deepeval.synthesizer.config import ContextConstructionConfig

context_config = ContextConstructionConfig(
    chunk_size=500,                  # characters or tokens per chunk, depending on version
    chunk_overlap=50,                # overlap between neighboring chunks
    max_contexts_per_document=3,     # cap on contexts built from each file
    max_context_length=3,            # chunks combined into one context
)

goldens = synthesizer.generate_goldens_from_docs(
    document_paths=["faq.txt"],
    context_construction_config=context_config,
)
```
## 8. Config Best Practices
* Start small. With num_goldens=5 you can see the effect of each setting quickly and cheaply.
* Change one config at a time. Otherwise you can’t tell which setting caused a difference in the output.
* Evolution costs more. Each evolution is another LLM call per golden, so num_evolutions=2 roughly doubles that part of the cost.
* Filtration can reduce the count. If the quality threshold is high, you may get fewer goldens than you requested.