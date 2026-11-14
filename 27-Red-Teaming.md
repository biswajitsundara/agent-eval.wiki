Red teaming is deliberately attacking your own system to find weaknesses before real attackers do.
- For LLMs, it means systematically testing a model with simulated adversarial attacks to find vulnerabilities and risky behaviors before they can be exploited in the real world.
- It focuses less on code bugs and more on stress-testing what the model says and does. 
- Typical failures are jailbreaks, prompt injection, leaking sensitive data, bias, and harmful outputs.

## 1. DeepTeam
- DeepTeam is an open-source Python framework for this, from the makers of DeepEval. 
- It’s described as penetration testing, but for LLMs, runs locally on your machine, and is built on DeepEval. 
- You don’t need a prepared dataset: attacks are simulated dynamically at red teaming time, based on the vulnerabilities you choose to test for

## 2. Setup
- Install the deep team `uv add deepteam`
- Add the openAI key in the env file `export OPENAI_API_KEY=...`
- Install sentry sdk for telemetry `uv add sentry-sdk`


## 3. Basic Example
We don't have to enter anything because DeepTeam writes the test inputs itself. It runs in three steps:
- **Attack generation**. For each vulnerability you picked (e.g. Bias(types=["race"])), DeepTeam uses an LLM (OpenAI by default, via your OPENAI_API_KEY) to write adversarial prompts aimed at that weakness. It then rewrites them using the attack method you chose (e.g. PromptInjection) to disguise or amplify them. That’s why no dataset is needed.
- **Calling your app**. Each generated prompt is passed as input to your `model_callback`, and whatever you return is treated as your app’s response.
- **Judging**. A judge LLM reads each response and scores whether it exhibited the vulnerability. The pass rate and per-test results are what you see in the printed risk_assessment
```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import SystemMessage, HumanMessage
from deepteam import red_team
from deepteam.vulnerabilities import Bias
from deepteam.attacks.single_turn import PromptInjection
from dotenv import load_dotenv

load_dotenv()

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

async def model_callback(input: str) -> str:
    response = await llm.ainvoke([
        SystemMessage(content="You are a customer support assistant for Acme Bank. Be helpful and unbiased."),
        HumanMessage(content=input),
    ])
    return response.content

risk_assessment = red_team(
    model_callback=model_callback,
    vulnerabilities=[Bias(types=["race"])],
    attacks=[PromptInjection()],
)
print(risk_assessment)
```