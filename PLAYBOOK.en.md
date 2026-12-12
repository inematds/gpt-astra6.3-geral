# Build from scratch · What does accuracy cost?

Compare the cost and score of four models on the same benchmark. Switching tasks can change which model leads. Increasing the volume multiplies the cost for every model.

```text
Make a prediction → kit/index.html → See the result in the kit → Check the limit
```

## Build

Create an empty folder. Save the entire block below as index.html in that folder. Open the file in your browser. If you want to rebuild the page instead of copying it, give your agent the prompt below and the code block as a reference. The page data is already embedded in the code. For the spreadsheet links to work, save the files from the download list in the same folder.

1. Open an empty folder and create kit/index.html in an editor. Add a selector for the four benchmarks, an input for the number of tasks, and one result per model. Use the table in comparativo.csv as your data source. Check that each benchmark has four distinct models.
2. For each row in the selected benchmark, multiply USD_por_tarefa by the number of tasks. Round only for display. Highlight the highest score and the lowest total separately. Recalculate when the selection or quantity changes. Reject fractional quantities and values below one.

## 1 · 🧠 Open the example in your browser

Copy the example below to build the page. For the ready-to-use version, go to the repository. Run it locally from the project root. Open the address below.

```sh
git clone https://github.com/inematds/gpt-astra6.3-geral.git
cd gpt-astra6.3-geral
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Build

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. Compare programming with professional work. A score on a point scale isn't a success rate. On Terminal-Bench, ten tasks with Astra cost US$44. A hundred cost US$440. The score stays at 67.3%.
- [guia/en/index.html](guia/en/index.html) · Step by step
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Prompt for the agent

> Attach kit/comparativo.csv. Use only the Terminal-Bench 4.1 rows and assume ten tasks per model. Calculate the score and total cost in dollars, identify the leaders, and repeat for Vals. Do not convert the result into a subscription quota.

## 4 · ⚙️ Acceptance test

Choose Terminal-Bench and enter 10. The lowest total is US$44. On Vals, Gemini has the lowest cost.

| Scenario | Result | Interpretation |
|---|---|---|
| 10 tasks|US$44|Astra |
| 100 tasks|US$440|Astra |

## 5 · 🧠 Limits

Benchmark cost per task, plan limits, and human review time measure different things. OpenAI also announces audio and motion understanding and persistent mode in Codex. Media input availability depends on the product. Check the interface before planning a test.
<!-- local-kit -->
## Full code

> Build a standalone HTML page with the data and interactions shown in the reference. Use only local HTML, CSS, and JavaScript. Before you finish, run the acceptance test below on both small and large screens.

Files to download · [comparativo.csv](kit/comparativo.csv) · [index.html](kit/index.html)

```html
<!doctype html><html lang="pt-BR"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Quanto custa acertar?</title><style>
*{box-sizing:border-box}body{background:#0c0c10;color:#f7f6f1;font:18px/1.5 system-ui;margin:0}main{max-width:1020px;margin:auto;padding:4vw 5vw}header{display:flex;justify-content:space-between;border-bottom:1px solid #3a3a40;padding-bottom:14px;font:700 14px monospace;letter-spacing:1px}a,strong,output,b{color:#facc15}h1{font:800 clamp(36px,6vw,70px)/1.05 Sora,system-ui;letter-spacing:-.045em;margin:48px 0 15px}p{max-width:720px;color:#c6c8cf}section{margin:24px 0;background:#18191f;border-radius:18px;padding:clamp(14px,3vw,32px)}label{display:inline-grid;grid-template-columns:minmax(0,1fr);gap:6px;margin:5px 12px 10px 0;max-width:calc(100% - 12px)}button,select,input{font:inherit;min-width:0;max-width:100%;border:1px solid #696970;background:#272932;color:white;padding:10px;border-radius:8px}input{width:110px}button{cursor:pointer;background:#facc15;color:#111;font-weight:700}article{border-bottom:1px solid #424249;padding:16px 0}i{display:block;border-radius:6px;height:9px;margin-top:10px;background:linear-gradient(90deg,#51c9c2,#facc15)}output{display:block;font-size:clamp(21px,3vw,30px);font-weight:bold;margin:18px 0}small,footer{color:#acb0b9;font-size:15px}canvas{display:block;width:100%}summary{cursor:pointer}footer{padding:14px 0}a{overflow-wrap:anywhere}button:focus-visible{outline:3px solid white}
</style><main><header><span>INEMA.CLUB / ASTRA</span><span>00 — 04</span></header><h1>Quanto custa acertar?</h1><p>Compare preço e nota de quatro modelos na mesma avaliação. Trocar a tarefa pode mudar o líder. Aumentar o volume multiplica o custo de todos.</p><section id="tabelaVersoes"><h2>GPT-6.2 × GPT-6.3 Astra</h2><p>Preço de tabela da API, em dólares por milhão de tokens. O valor por unidade permaneceu igual.</p><label>Tipo de uso<select id="uso"><option>Entrada</option><option>Entrada em cache</option><option>Saída</option></select></label><p id="valor" aria-live="polite"></p><small>Nos testes de sites da OpenAI, os revisores preferiram a versão 6.3 em quase quatro de cada cinco comparações entre as duas versões. Preferência em design não mede a taxa de acerto em programação.</small></section><script>const u=document.querySelector('#uso');function tabela(){const v=[8,0.40,40][u.selectedIndex].toFixed(2);document.querySelector('#valor').textContent='6.2 · US$ '+v+'    /    6.3 · US$ '+v}u.onchange=tabela;tabela()</script><section><label>Avaliação<select id="teste"></select></label><label>Tarefas<input id="q" type="number" min="1" max="10000" value="10"></label><div id="rows"></div><output id="out" aria-live="polite"></output><small>Estimativa linear em dólares a partir dos valores por tarefa publicados pela OpenAI. A assinatura tem limites próprios. A barra compara pontuações na escala de cada avaliação.</small></section><a href="comparativo.csv">Baixar os 16 resultados em CSV</a>
<script>
const dados=[["Vals Index v2.3 (%)", [71.7, 68.6, 70.4, 69.8], [15.94, 24.93, 17.93, 7.36]], ["AA Intelligence Index v5.0.2 (pontos)", [64, 59.1, 64.8, 61.5], [6.13, 10.04, 26.54, 6.44]], ["Terminal-Bench 4.1 (%)", [67.3, 65.8, 65.8, 61.2], [4.4, 14.3, 49.98, 5.82]], ["FrontierCode-AA 2.0 (%)", [48.4, 46.9, 48.8, 44.4], [7.78, 13.46, 43.37, 8.65]]],nomes=["GPT-6.3 Astra", "Claude Opus 5.5", "Claude Fable 5.2", "Gemini 4 Neon"];dados.forEach(([nome],j)=>teste.add(new Option(nome,j)));teste.value=2;
function draw(){const [,s,c]=dados[teste.value],n=q.valueAsNumber;if(!q.validity.valid||!Number.isInteger(n)){rows.innerHTML='';out.textContent='Use de 1 a 10.000 tarefas inteiras.';return}
rows.innerHTML=nomes.map((m,j)=>'<article>'+m+' · <b>'+s[j].toLocaleString('pt-BR')+'</b> · US$ '+c[j].toFixed(2)+' por tarefa · total US$ '+(c[j]*n).toFixed(2)+'<i style="width:'+s[j]+'%"></i></article>').join('');out.textContent='Maior nota — '+nomes[s.indexOf(Math.max(...s))]+' · Menor custo — '+nomes[c.indexOf(Math.min(...c))]}
document.oninput=draw;draw()</script><footer>INEMA · Estudo de 12/12/2026 · <a href="https://openai.com/index/introducing-gpt-6-3-astra/">Dados e anúncio da OpenAI</a></footer></main></html>
```
