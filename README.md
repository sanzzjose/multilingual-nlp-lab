# multilingual-nlp-lab

Laboratorio personal de Procesamiento del Lenguaje Natural (PLN) centrado en la
clasificacion de texto multilingue. Recoge experimentos propios que abordan un
mismo tipo de problema desde tres familias de tecnicas, para compararlas de forma
sistematica:

- Modelos estadisticos de lenguaje (n-gramas de caracteres y de palabras).
- Modelos vectoriales (TF-IDF combinado con clasificadores supervisados).
- Modelos neuronales (redes feedforward y recurrentes: RNN, LSTM, BiLSTM).

## Objetivo

Estudiar, sobre tareas reales de clasificacion de texto (identificacion de idioma,
deteccion de emociones, clasificacion de documentos, deteccion de intenciones),
que aporta y que limita cada enfoque: capacidad predictiva, interpretabilidad,
coste computacional y comportamiento ante textos cortos o vocabulario no visto.

## Estructura

- `notebooks/` — cuadernos de cada experimento, con la explicacion paso a paso.
- `data/` — descripcion y, cuando su tamano lo permite, los datos de cada tarea.

(Se ira completando a medida que avanza el laboratorio.)

## Entorno

- Python 3, ejecucion en CPU.
- Dependencias en `requirements.txt`. Las versiones exactas usadas en cada
  experimento se registran junto al propio experimento para garantizar la
  reproducibilidad.

## Datos

Cada conjunto de datos se documenta en `data/`, indicando su origen. Los datasets
voluminosos no se versionan en el repositorio: se describe como obtenerlos.
