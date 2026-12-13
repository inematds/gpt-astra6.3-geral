# Construir desde cero · ¿Cuánto cuesta acertar?

Compara el precio y la puntuación de cuatro modelos en la misma evaluación. Cambiar la tarea puede cambiar qué modelo queda primero. Aumentar el volumen multiplica el costo de todos.

```text
Haz una predicción → kit/index.html → Mira el resultado en el kit → Comprueba el límite
```

## Construcción

Crea una carpeta vacía. Guarda en ella el bloque completo de abajo como index.html. Abre el archivo en el navegador. Si prefieres reconstruir la página en lugar de copiarla, dale a tu agente la solicitud de abajo y el bloque de código como referencia. Los datos de la página ya están incluidos en el código. Para que funcionen los enlaces a las hojas de cálculo, guarda los archivos de la lista de descargas en la misma carpeta.

1. Abre una carpeta vacía y crea kit/index.html en un editor. Añade un selector para las cuatro pruebas, un campo para la cantidad y un resultado por modelo. Usa como base la tabla del archivo comparativo.csv. Comprueba que cada evaluación tenga cuatro modelos distintos.
2. Para cada fila de la evaluación seleccionada, multiplica USD_por_tarefa por la cantidad. Redondea solo al mostrar el resultado. Marca por separado la puntuación más alta y el costo total más bajo. Vuelve a calcular cuando cambie la selección o la cantidad. Rechaza las fracciones y las cantidades menores que uno.

## 1 · 🧠 Abre el ejemplo en el navegador

Copia el ejemplo de abajo para crear la página. Para obtener la versión lista para usar, ve al repositorio. Ejecuta el comando localmente desde la raíz del proyecto. Abre la dirección que aparece abajo.

```sh
git clone https://github.com/inematds/gpt-astra6.3-geral.git
cd gpt-astra6.3-geral
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Construcción

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. Compara tareas de programación con tareas profesionales. Un resultado en una escala de puntos no es una tasa de éxito. En Terminal-Bench, diez tareas con Astra cuestan US$ 44. Cien cuestan US$ 440. La puntuación es del 67,3%.
- [guia/es/index.html](guia/es/index.html) · Paso a paso
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Solicitud para el agente

> Adjunta kit/comparativo.csv. Usa solo las filas de Terminal-Bench 4.1, con diez tareas por modelo. Calcula la puntuación y el costo total en dólares, identifica los líderes y repite el cálculo para Vals. No conviertas el resultado en una cuota de suscripción.

## 4 · ⚙️ Prueba de aceptación

Elige Terminal-Bench e introduce 10. El total más bajo es US$ 44. En Vals, Gemini tiene el menor costo.

| Escenario | Resultado | Interpretación |
|---|---|---|
| 10 tareas|US$ 44|Astra |
| 100 tareas|US$ 440|Astra |

## 5 · 🧠 Límites

El precio por tarea en la prueba, los límites del plan y el tiempo de revisión humana miden cosas diferentes. OpenAI también anuncia comprensión de audio y movimiento y un modo persistente en Codex. La posibilidad de usar contenido multimedia como entrada depende del producto. Comprueba la interfaz antes de planificar una prueba.
<!-- local-kit -->
## Código completo

> Crea una página HTML independiente con los datos y las interacciones de la referencia. Usa únicamente HTML, CSS y JavaScript locales. Antes de terminar, ejecuta la prueba de aceptación de abajo en pantallas pequeñas y grandes.

Archivos para descargar · [comparativo.csv](kit/comparativo.csv) · [index.html](kit/index.html)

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
