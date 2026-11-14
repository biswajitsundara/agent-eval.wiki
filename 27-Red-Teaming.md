Red teaming is deliberately attacking your own system to find weaknesses before real attackers do.
- For LLMs, it means systematically testing a model with simulated adversarial attacks to find vulnerabilities and risky behaviors before they can be exploited in the real world.
- It focuses less on code bugs and more on stress-testing what the model says and does. 
- Typical failures are jailbreaks, prompt injection, leaking sensitive data, bias, and harmful outputs.

## DeepTeam
- DeepTeam is an open-source Python framework for this, from the makers of DeepEval. 
- It’s described as penetration testing, but for LLMs, runs locally on your machine, and is built on DeepEval. 
- You don’t need a prepared dataset: attacks are simulated dynamically at red teaming time, based on the vulnerabilities you choose to test for

## Setup
- Install the deep team `uv add deepteam`
- Add the openAI key in the env file `export OPENAI_API_KEY=...`