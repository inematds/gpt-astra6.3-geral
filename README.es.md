# ¿Cuánto cuesta acertar? · Cuatro IA en la misma prueba

[![¿Cuánto cuesta acertar? La IA más cara no fue la que más acertó](guia/assets/banner-es.jpg)](https://inematds.github.io/gpt-astra6.3-geral/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Un comparador para quienes pagan por usar IA y quieren saber cuál vale lo que cuesta. Compara el GPT-6.3 Astra, el Claude Opus 5.5, el Claude Fable 5.2 y el Gemini 4 Neon. Muestra el puntaje y el precio por tarea de cada modelo en cuatro pruebas publicadas por OpenAI. Elige la prueba, escribe cuántas tareas quieres hacer y ve el costo al instante. Solo necesitas un navegador. Las cifras son de OpenAI, la empresa que desarrolla Astra. INEMA organizó los datos y verificó los cálculos sin repetir las pruebas.

## 📖 Guía de uso

Guía completa en **https://inematds.github.io/gpt-astra6.3-geral/guia/es/**

Abre el comparador en tu navegador en https://inematds.github.io/gpt-astra6.3-geral/kit/

<!-- VIDEO: gpt-astra6.3-geral -->

## Empieza pegando esta solicitud en tu IA

Adjunta la hoja de cálculo [`kit/comparativo.csv`](kit/comparativo.csv) (en portugués) y pega lo siguiente:

```text
Adjunto la hoja de cálculo comparativo.csv. Contiene el puntaje y el precio por tarea de cuatro IA en cuatro pruebas. OpenAI publicó estas cifras en diciembre de 2026.

Si no adjunté la hoja de cálculo, detente y pídemela. Está en https://github.com/inematds/gpt-astra6.3-geral, en la carpeta kit.

1. Pregúntame qué tipo de trabajo hago y cuántas tareas hago al mes. Espera mi respuesta.
2. Elige la prueba que más se parezca a mi trabajo y explica por qué. Si ninguna se parece, dímelo.
3. Muestra en una tabla el puntaje de cada IA y el costo estimado para mi número de tareas. Indica por separado cuál obtuvo el puntaje más alto y cuál tiene el costo más bajo. No elijas una sola ganadora.
4. No mezcles resultados en puntos con resultados en porcentajes. No conviertas el costo estimado en el precio de una suscripción.
5. Prepara una prueba corta para comparar dos IA con una tarea mía. Dame la misma instrucción para las dos, explica qué cuenta como correcto y dime dónde anotar los minutos que tardo en corregir.
6. Al final, di en una frase qué no demuestra esta comparación.
Usa un lenguaje sencillo.
```

## Límites

- Las cifras vienen del anuncio de OpenAI. OpenAI eligió las pruebas y aquí mostramos cuatro de las nueve.
- El precio es el promedio por tarea de cada prueba. Tu tarea puede costar más o menos.
- El precio por uso y el de una suscripción se calculan por separado.
- El AA Intelligence Index expresa el resultado en puntos. El puntaje no indica el porcentaje de aciertos.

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
| `kit/index.html` | El comparador muestra la prueba, la cantidad de tareas, el puntaje y el costo |
| `kit/comparativo.csv` | Los 16 resultados con la prueba, el modelo, el puntaje y el precio en US$ por tarea |
| `guia/` | Esta explicación en tres idiomas |

Para hacer la prueba, elige Terminal-Bench 4.1 con 10 tareas. También puedes comprobar los resultados con la hoja de cálculo:

```sh
python3 -c "import csv; [print(r['modelo'], r['nota'], round(float(r['USD_por_tarefa'])*10, 2)) for r in csv.DictReader(open('kit/comparativo.csv')) if 'Terminal' in r['teste']]"
```

Resultado esperado: Astra 67.3 e 44.0; Opus 65.8 e 143.0; Fable 65.8 e 499.8; Gemini 61.2 e 58.2.

## El proceso de principio a fin

1. 🧠 Elige las pruebas y copia los puntajes y precios del anuncio · `kit/comparativo.csv`
2. ⚙️ Multiplica el precio por la cantidad de tareas e identifica el puntaje más alto y el costo más bajo · `kit/index.html`
3. ⚙️ Verifica el cálculo · comando de prueba de arriba
4. 🤖 Compara los modelos para tu caso con ayuda de tu IA · solicitud de arriba
5. 🧠 Haz el mismo trabajo con dos IA y anota los aciertos y cuántos minutos te lleva corregir cada resultado

Para construirlo desde cero, consulta el [PLAYBOOK](PLAYBOOK.es.md) · Fuente del cálculo: [anuncio de OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)
