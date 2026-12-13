# ¿Cuánto cuesta acertar? · Cuatro IA en la misma prueba

[![¿Cuánto cuesta acertar? Una IA que costaba 11 veces más acertó menos](guia/assets/banner-es.jpg)](https://inematds.github.io/gpt-astra6.3-geral/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Un comparador para quienes pagan por usar IA y quieren saber cuál vale lo que cuesta. Compara GPT-6.3 Astra, Claude Opus 5.5, Claude Fable 5.2 y Gemini 4 Neon. Muestra el puntaje y el precio por tarea en cuatro pruebas publicadas por OpenAI. Tú eliges la prueba, ingresas la cantidad de tareas y ves el costo al instante. Para usarlo, solo necesitas un navegador. Los datos vienen de OpenAI, la empresa que creó Astra. INEMA organizó los datos y verificó los cálculos, pero no repitió las pruebas.

## 📖 Guía de uso

Guía completa: **https://inematds.github.io/gpt-astra6.3-geral/guia/es/**

Abre el comparador en el navegador: https://inematds.github.io/gpt-astra6.3-geral/kit/

El kit está en portugués.

## 🎬 Vídeo

[![Pagó 11× más. Acertó menos. (44 s, voz en portugués)](videos/astra63-0s.jpg)](https://inematds.github.io/gpt-astra6.3-geral/videos/)

**[Pagó 11× más. Acertó menos. (44 s, voz en portugués)](https://inematds.github.io/gpt-astra6.3-geral/videos/)**

## Empieza pegando este pedido en tu IA

Adjunta la hoja de cálculo [`kit/comparativo.csv`](kit/comparativo.csv) (en portugués) y pega:

```text
Adjunto la hoja de cálculo comparativo.csv con la puntuación y el costo por tarea de cuatro IA en cuatro pruebas. OpenAI publicó estos datos en diciembre de 2026.

Si no adjunté la hoja, detente y pídemela. Está en https://inematds.github.io/gpt-astra6.3-geral/kit/comparativo.csv

1. Pregúntame qué tipo de trabajo hago y cuántas tareas hago al mes. Espera mi respuesta.
2. Elige la prueba que más se parezca a mi trabajo y dime por qué. Si ninguna se parece, dímelo.
3. Muestra en una tabla la puntuación de cada IA y el costo estimado para mi número de tareas. Indica por separado cuál obtuvo la puntuación más alta y cuál tuvo el costo más bajo. No inventes una sola ganadora.
4. No mezcles las puntuaciones en puntos con las que se expresan en porcentajes. No conviertas el resultado en el precio de una suscripción.
5. Prepara una prueba breve para que pueda usar una tarea mía con dos IA. Dime qué pedirles a las dos, qué cuenta como un resultado correcto y dónde anotar los minutos que tarde en corregirlo.
6. Al final, dime en una frase qué no demuestra esta comparación.
Usa un lenguaje sencillo.
```

## Límites

- Los datos vienen del anuncio de OpenAI. OpenAI eligió las pruebas y aquí mostramos cuatro de las nueve.
- El precio es el promedio por tarea en cada prueba. Tu tarea puede costar más o menos.
- El precio por uso y el de la suscripción se calculan por separado.
- El AA Intelligence Index expresa el puntaje en puntos, no en porcentaje de aciertos.

---

## Instalación técnica

Necesitas un navegador. Para ejecutarlo en tu equipo, también necesitas `git` y Python 3. No hace falta una clave de API.

```sh
git clone https://github.com/inematds/gpt-astra6.3-geral.git
cd gpt-astra6.3-geral
python3 -m http.server 8091 --bind 127.0.0.1
```

Abre http://127.0.0.1:8091/kit/

| Archivo | Qué es |
|---|---|
| `kit/index.html` | El comparador muestra la prueba, la cantidad de tareas, el puntaje y el costo. |
| `kit/comparativo.csv` | Contiene los 16 resultados con la prueba, el modelo, el puntaje y el costo en US$ por tarea. |
| `guia/` | Esta explicación en tres idiomas. |

Para probarlo, elige «Programação no computador (Terminal-Bench 4.1)» con 10 tareas. También puedes verificar el cálculo con la hoja de cálculo:

```sh
python3 -c "import csv; [print(r['modelo'], r['nota'], round(float(r['USD_por_tarefa'])*10, 2)) for r in csv.DictReader(open('kit/comparativo.csv')) if 'Terminal' in r['teste']]"
```

Resultado esperado: Astra 67.3 y 44.0; Opus 65.8 y 143.0; Fable 65.8 y 499.8; Gemini 61.2 y 58.2.

## El proceso, de principio a fin

1. 🧠 Elegir las pruebas y copiar el puntaje y el precio del anuncio · `kit/comparativo.csv`
2. ⚙️ Multiplicar el precio por la cantidad de tareas e indicar el puntaje más alto y el costo más bajo · `kit/index.html`
3. ⚙️ Verificar el cálculo · comando de prueba de arriba
4. 🤖 Hacer la comparación para tu caso con tu IA · pedido de arriba
5. 🧠 Hacer el mismo trabajo con dos IA y anotar los aciertos y los minutos que llevó corregir los errores

Para construirlo desde cero, consulta el [PLAYBOOK](PLAYBOOK.es.md). Fuente de los datos: [anuncio de OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)
