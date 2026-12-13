# What does it cost to get it right? · Four AI models take the same test

[![What does it cost to get it right? An AI model that cost 11 times as much scored lower](guia/assets/banner-en.jpg)](https://inematds.github.io/gpt-astra6.3-geral/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

A comparison tool for anyone who pays for AI and wants to know which model is worth the price. It puts GPT-6.3 Astra, Claude Opus 5.5, Claude Fable 5.2, and Gemini 4 Neon side by side, showing each model’s score and cost per task on four benchmarks published by OpenAI. Choose a benchmark, enter the number of tasks, and see the total cost right away. All you need is a browser. The figures come from OpenAI, which makes Astra. INEMA organized the results and checked the math without rerunning the benchmarks.

## 📖 User guide

Read the full guide at **https://inematds.github.io/gpt-astra6.3-geral/guia/en/**

Open the comparison tool in your browser at https://inematds.github.io/gpt-astra6.3-geral/kit/

## 🎬 Video

[![Paid 11× more. Got fewer right. (44 s, spoken in Portuguese)](videos/astra63-0s.jpg)](https://inematds.github.io/gpt-astra6.3-geral/videos/)

**[Paid 11× more. Got fewer right. (44 s, spoken in Portuguese)](https://inematds.github.io/gpt-astra6.3-geral/videos/)**

## Start by pasting this prompt into your AI tool

Attach the [`kit/comparativo.csv`](kit/comparativo.csv) spreadsheet (in Portuguese) and paste this prompt.

```text
I'm attaching comparativo.csv, a spreadsheet with the scores and costs per task for four AI models across four tests. OpenAI published these figures in December 2026.

If the spreadsheet is missing, stop and ask me to attach it. It's available at https://inematds.github.io/gpt-astra6.3-geral/kit/comparativo.csv

1. Ask what kind of work I do and how many tasks I do each month. Wait for my answer.
2. Pick the test closest to my work and explain why. If none of the tests is a good match, say so.
3. Show each AI model's score and estimated cost for my monthly workload in a table. Identify the highest score and the lowest cost separately. Don't name an overall winner.
4. Keep scores in points separate from percentages. Don't treat the estimated cost as a subscription price.
5. Design a quick test I can run with two AI tools using one of my own tasks. Give me the same prompt to use in both, tell me what counts as a correct result, and show me where to record the minutes I spend making corrections.
6. End with one sentence on what this comparison can't prove.
Use plain language.
```

## Limitations

- The figures come from OpenAI’s announcement. OpenAI chose the benchmarks, and we show four of the nine.
- The price is the average cost per task for each benchmark. Your task may cost more or less.
- Usage costs and subscription fees are calculated separately.
- The AA Intelligence Index reports scores in points rather than as percentages of correct answers.

---

## Technical setup

You’ll need a browser. To run the tool locally, you’ll also need `git` and Python 3. No API key is required.

```sh
git clone https://github.com/inematds/gpt-astra6.3-geral.git
cd gpt-astra6.3-geral
python3 -m http.server 8091 --bind 127.0.0.1
```

Open http://127.0.0.1:8091/kit/

| File | What it contains |
|---|---|
| `kit/index.html` | The comparison tool, with the benchmark, task count, score, and total cost |
| `kit/comparativo.csv` | All 16 results, with the benchmark, model, score, and US$ per task |
| `guia/` | This explanation in three languages |

The kit interface is in Portuguese. To test it, select “Programação no computador (Terminal-Bench 4.1)” and enter 10 tasks. You can also check the spreadsheet with this command.

```sh
python3 -c "import csv; [print(r['modelo'], r['nota'], round(float(r['USD_por_tarefa'])*10, 2)) for r in csv.DictReader(open('kit/comparativo.csv')) if 'Terminal' in r['teste']]"
```

Expected results: Astra 67.3 and 44.0; Opus 65.8 and 143.0; Fable 65.8 and 499.8; Gemini 61.2 and 58.2.

## The process from start to finish

1. 🧠 Choose the benchmarks and copy the scores and prices from the announcement · `kit/comparativo.csv`
2. ⚙️ Multiply the cost per task by the number of tasks and identify the highest score and lowest total cost · `kit/index.html`
3. ⚙️ Check the math · test command above
4. 🤖 Use your AI tool to build a comparison for your own use case · prompt above
5. 🧠 Run the same task on two AI models and record what each got right and how many minutes you spent making corrections

Build it from scratch with the [PLAYBOOK](PLAYBOOK.en.md) · Source: [OpenAI’s announcement](https://openai.com/index/introducing-gpt-6-3-astra/)
