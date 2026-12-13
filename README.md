# Quanto custa acertar? · Quatro IAs na mesma prova

[![Quanto custa acertar? Uma IA 11 vezes mais cara acertou menos](guia/assets/banner.jpg)](https://inematds.github.io/gpt-astra6.3-geral/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Um comparador para quem paga por IA e quer saber qual vale o que cobra. Ele põe lado a lado o GPT-6.3 Astra, o Claude Opus 5.5, o Claude Fable 5.2 e o Gemini 4 Neon, com a nota e o preço por tarefa em quatro provas publicadas pela OpenAI. Você escolhe a prova, digita a quantidade de tarefas e vê a conta na hora. Para usar, basta um navegador. Os números são da OpenAI, que fabrica o Astra; o INEMA organizou e conferiu a conta, mas não refez as provas.

## 📖 Guia de uso

Guia completo: **https://inematds.github.io/gpt-astra6.3-geral/guia/**

Abrir o comparador no navegador: https://inematds.github.io/gpt-astra6.3-geral/kit/

## 🎬 Vídeo

[![Pagou 11× mais. Acertou menos. (44 s, fala em português)](videos/astra63-0s.jpg)](https://inematds.github.io/gpt-astra6.3-geral/videos/)

**[Pagou 11× mais. Acertou menos. (44 s, fala em português)](https://inematds.github.io/gpt-astra6.3-geral/videos/)**

## Comece colando este pedido na sua IA

Anexe a planilha [`kit/comparativo.csv`](kit/comparativo.csv) e cole:

```text
Estou anexando a planilha comparativo.csv, com a nota e o preço por tarefa de quatro IAs em quatro provas. São números publicados pela OpenAI em dezembro de 2026.

Se a planilha não estiver anexada, pare e me peça. Ela está em https://inematds.github.io/gpt-astra6.3-geral/kit/comparativo.csv

1. Pergunte que tipo de trabalho eu faço e quantas tarefas por mês. Espere a minha resposta.
2. Escolha a prova mais parecida e diga por quê. Se nenhuma parecer, diga isso.
3. Mostre numa tabela a nota de cada IA e o gasto estimado para a minha quantidade. Separe a maior nota do menor gasto; não invente um vencedor único.
4. Não misture nota em pontos com nota em porcentagem. Não transforme o resultado em preço de assinatura.
5. Monte um teste curto para eu fazer em duas IAs com uma tarefa minha: o mesmo pedido para as duas, o que conta como certo e onde anoto os minutos de correção.
6. No fim, diga em uma frase o que esta comparação não prova.
Escreva em linguagem simples.
```

## Limites

- Os números saíram do anúncio da OpenAI. Ela escolheu as provas, e nós mostramos quatro das nove.
- O preço é a média por tarefa de cada prova. A sua tarefa pode gastar mais ou menos.
- Preço por uso não vira preço de assinatura. São contas diferentes.
- O AA Intelligence Index dá nota em pontos, não em porcentagem de acerto.

---

## Instalação técnica

Pré-requisitos: um navegador e, para rodar localmente, `git` e Python 3. Não usa chave de API.

```sh
git clone https://github.com/inematds/gpt-astra6.3-geral.git
cd gpt-astra6.3-geral
python3 -m http.server 8091 --bind 127.0.0.1
```

Abra http://127.0.0.1:8091/kit/

| Arquivo | O que é |
|---|---|
| `kit/index.html` | o comparador: prova, quantidade, nota e gasto |
| `kit/comparativo.csv` | os 16 resultados: prova, modelo, nota e US$ por tarefa |
| `guia/` | esta explicação em três idiomas |

Teste: escolha "Programação no computador (Terminal-Bench 4.1)" com 10 tarefas. Ou confira pela planilha:

```sh
python3 -c "import csv; [print(r['modelo'], r['nota'], round(float(r['USD_por_tarefa'])*10, 2)) for r in csv.DictReader(open('kit/comparativo.csv')) if 'Terminal' in r['teste']]"
```

Esperado: Astra 67.3 e 44.0; Opus 65.8 e 143.0; Fable 65.8 e 499.8; Gemini 61.2 e 58.2.

## O processo, do início ao fim

1. 🧠 Escolher as provas e copiar nota e preço do anúncio · `kit/comparativo.csv`
2. ⚙️ Multiplicar o preço pela quantidade e apontar maior nota e menor gasto · `kit/index.html`
3. ⚙️ Conferir a conta · comando de teste acima
4. 🤖 Montar a comparação do seu caso com a sua IA · pedido acima
5. 🧠 Fazer o mesmo trabalho em duas IAs e anotar acertos e minutos de correção

Construir do zero: [PLAYBOOK](PLAYBOOK.md) · Fonte: [anúncio da OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)
