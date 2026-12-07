# Cambridge B2 First — Speaking

Simulador de la prueba oral de Cambridge B2 First para ChatGPT con cuenta gratuita. Dura unos **14 minutos**, se hace por voz con el **cuaderno del candidato** (fotos y tareas) abierto en otra pantalla, y la nota es **sobre 20**.

> Material de práctica no oficial. No está afiliado ni respaldado por Cambridge University Press & Assessment ni Cambridge English, y la nota es una estimación. Más detalles en el [README principal](../README.md).

**Para montarlo:** sigue la [guía de montaje](../docs/guia_montaje.md) usando esta carpeta como `<examen>`.
**Durante el examen:** abre el [cuaderno del candidato](candidato/hojas_candidato.md).

## Archivos de esta carpeta

| Archivo | Para qué sirve | Qué haces con él |
|---|---|---|
| [`examinador/instrucciones.md`](examinador/instrucciones.md) | Instrucciones del proyecto Examinador | Copiar y pegar en las instrucciones del proyecto |
| [`examinador/banco_examenes.md`](examinador/banco_examenes.md) | Los 10 modelos, con las descripciones internas de las fotos | Subir al proyecto Examinador |
| [`evaluador/instrucciones.md`](evaluador/instrucciones.md) | Instrucciones del proyecto Evaluador | Copiar y pegar en las instrucciones del proyecto |
| [`evaluador/rubrica.md`](evaluador/rubrica.md) | Criterios de evaluación | Subir al proyecto Evaluador |
| [`evaluador/ejemplos_calibrados.md`](evaluador/ejemplos_calibrados.md) | Tres transcripciones ficticias ya evaluadas | Subir al proyecto Evaluador |
| [`candidato/hojas_candidato.md`](candidato/hojas_candidato.md) | Índice del cuaderno del candidato | Abrirlo en otra pantalla durante el examen |
| [`candidato/cuaderno/`](candidato/cuaderno/) | Una página por modelo, con las fotos y la tarea de la Parte 3 | Abrir solo la página que diga el examinador |
| [`candidato/img/`](candidato/img/) | Las 40 fotos del cuaderno | Nada: las páginas del cuaderno las muestran |
| [`candidato/fotos.md`](candidato/fotos.md) | Descripción y texto para generar cada foto (profesor) | Nada en ChatGPT: sirve para rehacer una foto |
| [`plan_pruebas.md`](plan_pruebas.md) | Casos de prueba para el profesor | Nada en ChatGPT: es para comprobar que todo funciona |

> Si vas a hacer el examen, **no leas `banco_examenes.md` ni `fotos.md`**, y no abras páginas del cuaderno que no te toquen: verías las preguntas y las fotos de otros modelos.

## Las cuatro partes

| Parte | Duración real (pareja) | Qué haces en el simulador |
|---|---|---|
| 1 | 2 min | Dices de dónde eres y respondes a 4 preguntas sobre ti |
| 2 | 4 min | Hablas 1 minuto comparando tus dos fotos y contestando la pregunta del cuaderno; escuchas a Sam hablar de sus fotos y respondes una pregunta corta sobre ellas |
| 3 | 4 min | Discutes con Sam una pregunta con cinco ideas (unos 2 min) y tenéis 1 minuto para decidir |
| 4 | 4 min | Respondes a 5 preguntas sobre el tema de la Parte 3; en dos de ellas contesta primero Sam y tú reaccionas |

Consejos para cada parte: [guía de montaje → Consejos para Cambridge B2 First](../docs/guia_montaje.md#consejos-para-cambridge-b2-first).

## Adaptaciones respecto al examen real

- **Fotos.** El modelo de voz no puede enseñar imágenes. Tienes abierto en otra pantalla el **cuaderno del candidato** ([`candidato/hojas_candidato.md`](candidato/hojas_candidato.md)), con una página por modelo: tus fotos, las de Sam y la tarea de la Parte 3. Tras elegir modelo, el examinador te dice qué página abrir y espera a que digas *"ready"*. El examinador conoce las fotos por descripciones internas que nunca lee en voz alta.
- **Pareja.** El examen real se hace en pareja. Aquí ChatGPT hace de examinador y también de tu compañero, **Sam**. Antes de hablar como Sam dice *"Sam speaking."* y al volver a ser examinador, *"Examiner speaking."*. Sam habla a nivel B2, interviene poco, te pide tu opinión, a veces no está de acuerdo y nunca resuelve la tarea por ti. En los modelos 1-5 empiezas tú la Parte 2; en los 6-10 empieza Sam.
- **Lo que se ha quitado:** la pregunta corta que el examinador hace a tu compañero sobre tus fotos, porque no evalúa nada tuyo. Todo lo que tú harías en el examen real se mantiene.

## Nota

Gramática y vocabulario, Organización del discurso, Comunicación interactiva y Valoración global, de 0 a 5: **nota sobre 20**. La pronunciación aparece como **"No valorable"** y no cuenta. La conversión a la escala Cambridge (160 = B2) es una estimación orientativa, **solo de la prueba de Speaking**: el resultado real de B2 First es la media de todas las pruebas.

## Los 10 modelos

| N.º | Título | Página del cuaderno | Quién empieza la Parte 2 |
|---|---|---|---|
| 1 | Around Where You Live | [Página 1](candidato/cuaderno/pagina_01.md) | Tú |
| 2 | Working Life | [Página 2](candidato/cuaderno/pagina_02.md) | Tú |
| 3 | Science and Discovery | [Página 3](candidato/cuaderno/pagina_03.md) | Tú |
| 4 | Getting Around | [Página 4](candidato/cuaderno/pagina_04.md) | Tú |
| 5 | Clothes and Style | [Página 5](candidato/cuaderno/pagina_05.md) | Tú |
| 6 | Staying Healthy | [Página 6](candidato/cuaderno/pagina_06.md) | Sam |
| 7 | Arts and Creativity | [Página 7](candidato/cuaderno/pagina_07.md) | Sam |
| 8 | Money and Saving | [Página 8](candidato/cuaderno/pagina_08.md) | Sam |
| 9 | The Natural World | [Página 9](candidato/cuaderno/pagina_09.md) | Sam |
| 10 | Technology at Home | [Página 10](candidato/cuaderno/pagina_10.md) | Sam |

Cada modelo tiene 3 categorías con 4 preguntas para la Parte 1, dos tareas de fotos, una tarea en pareja y 5 preguntas para la Parte 4.

## Las fotos

Las 40 fotos del cuaderno (4 por modelo) están incluidas en [`candidato/img/`](candidato/img/) y son originales de este proyecto, no material oficial de Cambridge. [`candidato/fotos.md`](candidato/fotos.md) guarda, para cada una, su descripción y el texto con el que generarla de nuevo; los nombres de archivo y el formato están explicados en [`candidato/img/LEEME.md`](candidato/img/LEEME.md).

## Fuentes

*B2 First* y *B2 First for Schools Sample Tests* y *Assessing Speaking Performance – Level B2*, de Cambridge English. Información oficial en [cambridgeenglish.org](https://www.cambridgeenglish.org).

---

[← Volver al README principal](../README.md)
