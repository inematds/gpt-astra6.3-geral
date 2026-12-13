# Construir do zero · Quanto custa acertar?

Compare preço e nota de quatro modelos na mesma avaliação. Trocar a tarefa pode mudar o líder. Aumentar o volume multiplica o custo de todos.

```text
Faça uma previsão → kit/index.html → Veja o resultado no kit → Confira o limite
```

## Construção

Crie uma pasta vazia. Dentro dela, salve o bloco completo abaixo como index.html. Abra esse arquivo no navegador. Se quiser reconstruir em vez de copiar, entregue o pedido abaixo e o bloco como referência ao seu agente. Os dados usados pela página já estão dentro do código. Os links de planilhas exigem os arquivos da lista de downloads, na mesma pasta.

1. Abra uma pasta vazia e crie kit/index.html em um editor. Adicione um seletor para os quatro testes, uma entrada de quantidade e uma saída por modelo. Use a tabela do arquivo comparativo.csv como base. Confira se cada avaliação tem quatro modelos distintos.
2. Para cada linha da avaliação selecionada, multiplique USD_por_tarefa pela quantidade. Arredonde só para exibir. Marque a maior nota e o menor total separadamente. Ao trocar a seleção ou quantidade, recalcule. Recuse frações e quantidades menores que um.

## 1 · 🧠 Abra o exemplo no navegador

Copie o exemplo abaixo para construir a página. Para obter a versão pronta, use o repositório. Execute localmente a partir da raiz do projeto. Abra o endereço abaixo.

```sh
git clone https://github.com/inematds/gpt-astra6.3-geral.git
cd gpt-astra6.3-geral
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Construção

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. Compare programação com trabalho profissional. Um resultado numa escala de pontos não é uma taxa de sucesso. No Terminal-Bench, dez tarefas com Astra dão US$ 44. Cem dão US$ 440. A nota fica em 67,3%.
- [guia/index.html](guia/index.html) · Passo a passo
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Pedido para o agente

> Anexe kit/comparativo.csv. Use apenas as linhas de Terminal-Bench 4.1, dez tarefas por modelo. Calcule nota e total em dólares, identifique os líderes e refaça para Vals. Não converta o resultado em cota de assinatura.

## 4 · ⚙️ Teste de aceitação

Escolha Terminal-Bench e digite 10. O menor total é US$ 44. Em Vals, o Gemini tem o menor custo.

| Cenário | Resultado | Leitura |
|---|---|---|
| 10 tarefas|US$ 44|Astra |
| 100 tarefas|US$ 440|Astra |

## 5 · 🧠 Limites

Preço por tarefa no teste, limites do plano e tempo humano de revisão medem coisas diferentes. A OpenAI também anuncia compreensão de áudio e movimento e modo persistente no Codex. A disponibilidade de entrada de mídia depende do produto. Verifique a interface antes de planejar um teste.
<!-- local-kit -->
## Código completo

> Construa uma página HTML independente com os dados e a interação da referência. Use apenas HTML, CSS e JavaScript local. Antes de concluir, reproduza o teste de aceitação abaixo em tela pequena e grande.

Arquivos para baixar · [comparativo.csv](kit/comparativo.csv) · [index.html](kit/index.html)

```html
<!doctype html><html lang="pt-BR"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Quanto custa acertar?</title><style>
*{box-sizing:border-box}body{background:#0c0c10;color:#f7f6f1;font:18px/1.5 system-ui;margin:0}main{max-width:1020px;margin:auto;padding:4vw 5vw}header{display:flex;justify-content:space-between;border-bottom:1px solid #3a3a40;padding-bottom:14px;font:700 14px monospace;letter-spacing:1px}a,strong,output,b{color:#facc15}h1{font:800 clamp(36px,6vw,70px)/1.05 Sora,system-ui;letter-spacing:-.045em;margin:48px 0 15px}p{max-width:720px;color:#c6c8cf}section{margin:24px 0;background:#18191f;border-radius:18px;padding:clamp(14px,3vw,32px)}label{display:inline-grid;grid-template-columns:minmax(0,1fr);gap:6px;margin:5px 12px 10px 0;max-width:calc(100% - 12px)}button,select,input{font:inherit;min-width:0;max-width:100%;border:1px solid #696970;background:#272932;color:white;padding:10px;border-radius:8px}input{width:110px}button{cursor:pointer;background:#facc15;color:#111;font-weight:700}article{border-bottom:1px solid #424249;padding:16px 0}i{display:block;border-radius:6px;height:9px;margin-top:10px;background:linear-gradient(90deg,#51c9c2,#facc15)}output{display:block;font-size:clamp(21px,3vw,30px);font-weight:bold;margin:18px 0}small,footer{color:#acb0b9;font-size:15px}canvas{display:block;width:100%}summary{cursor:pointer}footer{padding:14px 0}a{overflow-wrap:anywhere}button:focus-visible{outline:3px solid white}
details{margin:26px 0}summary{color:#facc15;font-weight:700}select{width:100%}</style><main><header><span>INEMA.CLUB</span><a href="../guia/">← Voltar ao guia</a></header><h1>Quanto custa acertar?</h1><p>Escolha a prova mais parecida com o seu trabalho e diga quantas tarefas você faz. A conta aparece embaixo, com a nota e o gasto de cada IA.</p><section><label>Tipo de trabalho<select id="teste"></select></label><label>Quantas tarefas<input id="q" type="number" min="1" max="10000" value="10"></label><div id="rows"></div><output id="out" aria-live="polite"></output><small>O gasto é o preço de uma tarefa, publicado pela OpenAI, vezes a quantidade que você digitou. Não serve para calcular assinatura, que tem preço fixo e limite próprio.</small></section><a href="comparativo.csv">Baixar os 16 resultados em CSV</a>
<script>
const dados=[["Trabalho profissional, de escritório (Vals Index v2.3)", [71.7, 68.6, 70.4, 69.8], [15.94, 24.93, 17.93, 7.36]], ["Uso geral, um pouco de tudo (AA Intelligence Index v5.0.2)", [64, 59.1, 64.8, 61.5], [6.13, 10.04, 26.54, 6.44]], ["Programação no computador (Terminal-Bench 4.1)", [67.3, 65.8, 65.8, 61.2], [4.4, 14.3, 49.98, 5.82]], ["Programação, prova com notas mais baixas (FrontierCode-AA 2.0)", [48.4, 46.9, 48.8, 44.4], [7.78, 13.46, 43.37, 8.65]]],nomes=["GPT-6.3 Astra", "Claude Opus 5.5", "Claude Fable 5.2", "Gemini 4 Neon"];dados.forEach(([nome],j)=>teste.add(new Option(nome,j)));teste.value=2;
const us=v=>'US$ '+v.toLocaleString('pt-BR',{minimumFractionDigits:2,maximumFractionDigits:2});
function draw(){const [,s,c]=dados[teste.value],n=q.valueAsNumber;if(!q.validity.valid||!Number.isInteger(n)){rows.innerHTML='';out.textContent='Use de 1 a 10.000 tarefas inteiras.';return}
rows.innerHTML=nomes.map((m,j)=>'<article>'+m+' · <b>'+s[j].toLocaleString('pt-BR')+(teste.value=='1'?' pontos':'% de nota')+'</b> · '+us(c[j])+' por tarefa · total '+us(c[j]*n)+'<i style="width:'+s[j]+'%"></i></article>').join('');out.textContent='Maior nota: '+nomes[s.indexOf(Math.max(...s))]+' · Menor gasto: '+nomes[c.indexOf(Math.min(...c))]}
document.oninput=draw;draw()</script><details><summary>É técnico? Preço por uso do GPT-6.2 e do GPT-6.3 Astra</summary><section id="tabelaVersoes"><p>Quem usa a IA dentro de um programa próprio paga por quantidade de texto, medida em tokens (pedaços de palavra). Estes são os preços por milhão de tokens. Eles não mudaram de uma versão para a outra.</p><label>O que é cobrado<select id="uso"><option>Texto que você envia</option><option>Texto repetido, já enviado antes</option><option>Texto que a IA escreve</option></select></label><p id="valor" aria-live="polite"></p></section></details><script>const u=document.querySelector('#uso');function tabela(){const v=[8,0.40,40][u.selectedIndex].toLocaleString('pt-BR',{minimumFractionDigits:2});document.querySelector('#valor').textContent='6.2 · US$ '+v+'    /    6.3 · US$ '+v}u.onchange=tabela;tabela()</script><footer>INEMA · Estudo de 12/12/2026 · <a href="https://openai.com/index/introducing-gpt-6-3-astra/">Dados e anúncio da OpenAI</a></footer></main></html>
```
