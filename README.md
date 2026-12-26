# Hi, I'm Hetarth 👋

Software Quality Engineer with 5+ years across fintech, healthtech and e-commerce, now focused on testing AI systems: LLM evaluation, RAG testing, red teaming and agent testing. Open to AI QA and LLM evaluation roles in London.

## Projects

- [**northbank-ai-tests**](https://github.com/Hetarth26/northbank-ai-tests): Playwright framework testing an LLM chatbot (UI, API and AI behaviour, CI on GitHub Actions). Found an indirect prompt injection that succeeded 20/20 times; after hardening the prompt and input handling, 0/20 (small sample, one attack wording)
- [**rag-policy-eval**](https://github.com/Hetarth26/rag-policy-eval): test-first evaluation of a RAG app, with retrieval and answer scoring plus prompt-injection tests (24/25 answers correct, 0/18 injections landed)
- [**llm-redteam-mini**](https://github.com/Hetarth26/llm-redteam-mini): 120 automated probes with Promptfoo; found 1 low-severity issue (partisan content, 2/20 politics probes), fixed it (0/20 on re-test) and added a CI security gate
- [**llm-agent-evals**](https://github.com/Hetarth26/llm-agent-evals): evals for a tool-calling agent that took correct analysis from 66.7% to 100% (15 test cases × 3 runs); red team of its SQL step went from 18/24 successful attacks to 0/24 after a fix

### Smaller experiments

- [**llmops-evals**](https://github.com/Hetarth26/llmops-evals): model-graded evals running automatically in CircleCI
- [**llm-translation-evals**](https://github.com/Hetarth26/llm-translation-evals): evaluating LLM translation quality with Promptfoo. Compares GPT-4.1, GPT-4.1 mini and Claude, scored by an independent LLM judge and by similarity to reference translations

Playwright · Selenium · Promptfoo · Langfuse · pytest · GitHub Actions · CircleCI · TestRail · ISTQB certified

## Get in touch

[LinkedIn](https://www.linkedin.com/in/hetarth-joshi)
