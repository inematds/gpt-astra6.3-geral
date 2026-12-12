# GPT-6.3 Astra · What does accuracy cost?

[![Astra](guia/assets/banner-en.jpg)](https://inematds.github.io/gpt-astra6.3-geral/guia/en/)

[PT](README.md) · [EN](README.en.md) · [ES](README.es.md) · [Guide](https://inematds.github.io/gpt-astra6.3-geral/guia/en/) · [Build from scratch](PLAYBOOK.en.md) · [Open the kit in Portuguese](https://inematds.github.io/gpt-astra6.3-geral/kit/)

Compare the cost and score of four models on the same benchmark. Switching tasks can change which model leads. Increasing the volume multiplies the cost for every model.

On Terminal-Bench 4.1, Astra scored 67.3% and Fable scored 65.8%. For ten tasks, the benchmark costs come to US$44 and US$499.80. See what changes when you switch benchmarks.

## The process from start to finish

1. 🧠 Open the example in your browser · `kit/index.html`
2. ⚙️ Check the expected result · Choose Terminal-Bench and enter 10. The lowest total is US$44. On Vals, Gemini has the lowest cost.
3. 🤖 Compare with a different input · Attach kit/comparativo.csv. Use only the Terminal-Bench 4.1 rows and assume ten tasks per model. Calculate the score and total cost in dollars, identify the leaders, and repeat for Vals. Do not convert the result into a subscription quota.

## Limits

Benchmark cost per task, plan limits, and human review time measure different things. OpenAI also announces audio and motion understanding and persistent mode in Codex. Media input availability depends on the product. Check the interface before planning a test.

[OpenAI · GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)

<!-- VIDEO: gpt-astra6.3-geral -->
