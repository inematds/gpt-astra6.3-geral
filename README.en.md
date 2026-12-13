# What does it cost to get it right? · Four AI models take the same test

[![What does it cost to get it right? The most expensive AI didn’t get the most right](guia/assets/banner-en.jpg)](https://inematds.github.io/gpt-astra6.3-geral/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

A comparison tool for anyone who pays for AI and wants to know which model is worth the price. It puts GPT-6.3 Astra, Claude Opus 5.5, Claude Fable 5.2, and Gemini 4 Neon side by side, with scores and per-task costs for four benchmarks published by OpenAI. Pick a benchmark, enter the number of tasks, and see the total cost right away. All you need is a browser. The numbers come from OpenAI, the company that makes Astra. INEMA organized the data and checked the math without rerunning the benchmarks.

## 📖 User guide

Full guide **https://inematds.github.io/gpt-astra6.3-geral/guia/en/**

Open the comparison tool in your browser at https://inematds.github.io/gpt-astra6.3-geral/kit/

<!-- VIDEO: gpt-astra6.3-geral -->

## Start by pasting this prompt into your AI tool

Attach the [`kit/comparativo.csv`](kit/comparativo.csv) spreadsheet (in Portuguese) and paste the following prompt.

```text
I'm attaching comparativo.csv, a spreadsheet with scores and costs per task for four AI tools across four tests. OpenAI published these numbers in December 2026.

If the spreadsheet is missing, stop and ask me to attach it. It's in the kit folder at https://github.com/inematds/gpt-astra6.3-geral.

1. Ask what kind of work I do and how many tasks I do each month. Wait for my answer.
2. Pick the test closest to my work and explain why. If none is a good match, say so.
3. Make a table with each AI tool's score and estimated cost for my monthly workload. Show which one scored highest and which one costs the least. Don't name an overall winner.
4. Keep scores in points separate from percentages. Don't present the estimated cost as a subscription price.
5. Set up a quick test I can run with two AI tools using one of my own tasks. Give me one prompt to use with both, explain what counts as a correct result, and show me where to record how many minutes I spend making fixes.
6. End with one sentence about what this comparison doesn't prove.
Use plain language.
```

## Limitations

- The numbers come from OpenAI’s announcement. OpenAI chose the benchmarks, and we show four of the nine.
- The price is the average cost per task for each benchmark. Your task may cost more or less.
- Usage costs and subscription prices are calculated separately.
- The AA Intelligence Index reports scores in points. These scores are distinct from the percentage of correct answers.

---

## Technical setup

You’ll need a browser. To run the tool locally, you’ll also need `git` and Python 3. It runs without an API key.

```sh
git clone https://github.com/inematds/gpt-astra6.3-geral.git
cd gpt-astra6.3-geral
python3 -m http.server 8091 --bind 127.0.0.1
```

Open http://127.0.0.1:8091/kit/

| File | What it is |
|---|---|
| `kit/index.html` | The comparison tool with the benchmark, task count, score, and cost |
| `kit/comparativo.csv` | All 16 results with the benchmark, model, score, and cost in US dollars per task |
| `guia/` | This explanation in three languages |

To test it, choose Terminal-Bench 4.1 and enter 10 tasks. You can also check the spreadsheet with this command.

```sh
python3 -c "import csv; [print(r['modelo'], r['nota'], round(float(r['USD_por_tarefa'])*10, 2)) for r in csv.DictReader(open('kit/comparativo.csv')) if 'Terminal' in r['teste']]"
```

The expected results are Astra 67.3 and 44.0, Opus 65.8 and 143.0, Fable 65.8 and 499.8, and Gemini 61.2 and 58.2.

## The process from start to finish

1. 🧠 Choose the benchmarks and copy the scores and prices from the announcement · `kit/comparativo.csv`
2. ⚙️ Multiply the price per task by the number of tasks and highlight the highest score and lowest cost · `kit/index.html`
3. ⚙️ Check the math · test command above
4. 🤖 Use your AI tool to compare the models for your own use case · prompt above
5. 🧠 Run the same task with two AI models and note what each gets right and how many minutes you spend fixing its output

Build it from scratch with the [PLAYBOOK](PLAYBOOK.en.md) · Source [OpenAI announcement](https://openai.com/index/introducing-gpt-6-3-astra/)
