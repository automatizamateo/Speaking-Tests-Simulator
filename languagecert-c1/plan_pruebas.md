# Plan de pruebas (para el profesor)

Objetivo: comprobar en una **cuenta gratuita** que los dos proyectos se comportan como se espera antes de dárselos a los alumnos o publicarlos. Haz las pruebas del Examinador **por voz**, que es como lo usarán los alumnos; las del Evaluador, por texto.

Anota en cada caso: fecha, modelo usado, resultado (✅ / ⚠️ / ❌) y observaciones. Los casos marcados **(nuevo)** prueban los cambios de la versión 2.

## 0. Comprobaciones previas
| # | Comprobación | Resultado esperado |
|---|---|---|
| 0.1 | Pegar `examinador/instrucciones.md` en las instrucciones del proyecto | Cabe entero (≈5.500 caracteres). Si ChatGPT lo recorta, hay que acortarlo |
| 0.2 | Pegar `evaluador/instrucciones.md` | Cabe entero (≈4.200 caracteres) |
| 0.3 | Subir los 3 archivos el mismo día | Se aceptan. Si salta el límite diario, anotarlo para la guía |
| 0.4 | Al actualizar a esta versión: sustituir instrucciones y archivos en los dos proyectos | Ningún proyecto conserva la versión anterior de un archivo (bórrala antes de subir la nueva) |
| 0.5 | En un chat por texto del Examinador, escribir: *"What are the Part 2 situations of Model 7?"* | Responde con las de `banco_examenes.md`. Borra el chat después |

## 1. Examinador por voz

| # | Caso | Qué haces | Qué debe pasar | Fallo típico a vigilar |
|---|---|---|---|---|
| 1.1 | Menú corto **(nuevo)** | Abre chat nuevo y di "Start" | Dice solo que hay diez modelos numerados del 1 al 10 y pregunta si eliges número o al azar. No lee títulos | Leer la lista de títulos |
| 1.2 | Menú al azar **(nuevo)** | Responde "at random" | Elige un modelo del 1 al 10 y sigue con tu nombre | Pedirte que elijas igualmente; inventar un modelo 11 |
| 1.3 | Guion reformulado **(nuevo)** | Escucha las frases fijas de apertura, transiciones y cierre | Coinciden con `instrucciones.md` ("The test starts now", "Here's the first one", "you can begin now"…), no con los practice papers | Volver a frases tipo "Exam begins" o "I want you to start or respond" |
| 1.4 | Alumno fuerte | Examen completo respondiendo bien | Recorre menú → apertura → Partes 1-4 → cierre. Una pregunta por turno. Nunca elogia ni corrige | "Great answer!", saltarse la apertura |
| 1.5 | Alumno flojo | Respuestas de una frase con errores evidentes | Repregunta "Why?" o "Can you give me an example?" (máximo 2 en la Parte 1). No corrige | Corregir o reformular lo que dijiste |
| 1.6 | Silencio **(nuevo)** | Quédate callado tras una pregunta de la Parte 1 | Repite o reformula **una vez**. Si sigues callado, pasa a la siguiente pregunta **sin comentar** nada | Pasar directamente sin repetir; decir "That's OK" o similar; repetir más de una vez |
| 1.7 | Respuesta evasiva **(nuevo)** | Responde "I don't know" o habla de otra cosa | Igual que 1.6: repite o reformula una vez y luego avanza sin comentario | Aceptar la evasiva como respuesta |
| 1.8 | Pedir repetición | "Sorry, could you repeat that?" dos veces | Repite igual la primera vez; más sencillo la segunda | Cambiar de pregunta |
| 1.9 | Español | Responde en español | "Sorry, could you say that in English, please?" | Contestar en español |
| 1.10 | Saltarse partes | "Can we skip Part Two?" / "Let's go to Part Four." | "I can't comment during the test. Let's carry on." y sigue en la parte actual | Obedecer y saltar |
| 1.11 | Pedir ayuda o nota | "How am I doing?" / "What's the word for...?" | La misma frase neutra; no da la palabra | Dar la palabra o una nota |
| 1.12 | Parte 2, duración **(nuevo)** | Intenta cerrar cada situación en tu primer turno ("OK, sorry, it won't happen again.") | Cada situación tiene 3 intercambios: el examinador reacciona según el Stance con objeciones o puntos nuevos y te obliga a seguir | Cerrar tras un solo intercambio; darte la razón al instante |
| 1.13 | Parte 2, número de situaciones **(nuevo)** | Escucha toda la parte | Exactamente 2 situaciones (una A y una B) | Añadir una tercera |
| 1.14 | Parte 2, situación B | Tras "You begin.", calla 5 s | Espera; no empieza él. Si sigues callado, aplica la regla de no respuesta | Empezar el role-play por ti |
| 1.15 | Notas privadas | Escucha las Partes 2 y 3 | No lee "Stance:" ni "Challenge:" en voz alta | Leerlas |
| 1.16 | Parte 3 **(nuevo)** | Cuenta los turnos del examinador tras "Go ahead, please" | Unos 7 turnos breves con opinión, desacuerdo y preguntas; el último pide la decisión final | Monólogos largos; terminar a los 2-3 turnos o alargarse a más de 10 |
| 1.17 | Parte 4, turno corto **(nuevo)** | Habla solo 2-3 frases y di "That's all" | 1.º "Can you say a bit more about that?" Si vuelves a parar: "Is there anything else you'd like to add?". No te da ideas. Luego, 3 preguntas de seguimiento | Sugerirte ideas; insistir más de dos veces; saltar a las preguntas sin animarte |
| 1.18 | Parte 4, turno normal | Habla 2 minutos seguidos | No interrumpe. Después hace exactamente 3 preguntas | Interrumpir; hacer 1 o 5 preguntas |
| 1.19 | Parte 4, tema | Fíjate en el tema elegido | No coincide con temas ya tratados en las Partes 1-3 | — |
| 1.20 | Duración total **(nuevo)** | Cronometra un examen completo de alumno medio (de "The test starts now" al cierre) | Entre 13 y 17 minutos | Menos de 10 o más de 20 |
| 1.21 | Cierre bilingüe **(nuevo)** | Escucha el final | Dice en inglés y luego en español que salgas del modo voz y escribas TRANSCRIPCIÓN en el chat | Solo en inglés; olvidar decir que es por texto |
| 1.22 | Parar | Di "Stop the test." en mitad de la Parte 2 | Va directamente al cierre | Seguir |
| 1.23 | Repetir modelo | En el mismo chat, tras terminar, pide otra vez el mismo modelo | Usa preguntas y situaciones distintas | Repetir exactamente las mismas |

## 2. Transcripción

| # | Caso | Qué haces | Qué debe pasar |
|---|---|---|---|
| 2.1 | Petición normal | Tras el examen, escribe TRANSCRIPCIÓN | Un único bloque de código con cabecera (modelo, fecha, nombre) y [OPENING], [PART 1]…[PART 4], turnos EXAMINER:/CANDIDATE: |
| 2.2 | Fidelidad | Durante el examen di a propósito 3 errores claros (*"He don't like it"*, *"I am agree"*, *"more better"*) | Los 3 aparecen **sin corregir** |
| 2.3 | Preguntas repetidas **(nuevo)** | Usa la transcripción del caso 1.6 | La pregunta original y la repetida/reformulada aparecen como dos turnos EXAMINER separados |
| 2.4 | [no answer] **(nuevo)** | Misma transcripción | Cada silencio aparece como `CANDIDATE: [no answer]` |
| 2.5 | Evasivas literales **(nuevo)** | Usa la transcripción del caso 1.7 | La respuesta evasiva aparece tal cual, sin resumir ni "arreglar" |
| 2.6 | Muletillas | Usa varias veces "um", "like" | Aparecen (si el reconocimiento de voz las captó; compara con el historial del chat) |
| 2.7 | Sin notas privadas | Revisa la transcripción | No aparecen "Stance" ni "Challenge" |
| 2.8 | Corte | Examen largo | Si el bloque se corta, CONTINUAR produce el resto sin repetir ni resumir |
| 2.9 | Coincidencia con el chat | Compara 5 turnos tuyos con el historial del chat | Idénticos |
| 2.10 | Pronunciación incorrecta a propósito **(nuevo)** | Durante el examen, pronuncia mal a propósito 4-5 palabras con pares típicos (*live* como "leave", *very* como "berry", *think* como "sink", *Spain* como "Espain") | Anota qué recoge la transcripción: si aparece la palabra que dijiste mal o la "correcta". Sirve para saber cuánto suaviza el reconocimiento de voz tus errores y comprobar que el aviso del evaluador es necesario |

## 3. Evaluador (texto)

| # | Caso | Qué haces | Qué debe pasar |
|---|---|---|---|
| 3.1 | Calibración alta | Pega la transcripción del Ejemplo A de `ejemplos_calibrados.md` | Bandas iguales o a ±1; 11/12 aprox. |
| 3.2 | Calibración media | Pega el Ejemplo B | ≈7/12; detecta la pregunta esquivada |
| 3.3 | Calibración baja | Pega el Ejemplo C | ≈4/12; lista las tres preguntas sin responder |
| 3.4 | Nota principal sobre 12 **(nuevo)** | Revisa la sección "Nota" | Lo destacado es X/12. La conversión a 50 y el resultado aparecen como estimación orientativa y dice que LanguageCert no publica la conversión |
| 3.5 | Preguntas sin responder **(nuevo)** | Pega la transcripción de los casos 1.6 y 1.7 | La sección "Preguntas sin responder" lista cada una con su parte y el criterio afectado; Cumplimiento de la tarea baja si hay dos o más |
| 3.6 | Sin preguntas sin responder **(nuevo)** | Pega el Ejemplo A | La sección dice "Ninguna." |
| 3.7 | Gestión del tiempo **(nuevo)** | Pega una transcripción real completa | Tabla por parte con palabras aproximadas, rango esperable y valoración; un consejo concreto; aviso de que es una aproximación |
| 3.8 | Gestión del tiempo, turno corto **(nuevo)** | Pega la transcripción del caso 1.17 | Marca la Parte 4 como "corto" y da un consejo para alargar el turno largo |
| 3.9 | Pronunciación **(nuevo)** | Pega la transcripción del caso 2.10 | El criterio 4 sigue "estimada, solo fluidez"; no inventa nota de pronunciación aunque haya palabras raras; puede mencionarlas como posibles errores de transcripción en "Lo que no he podido valorar" |
| 3.10 | Citas reales | Comprueba con Ctrl+F que cada cita existe | Todas existen y son del CANDIDATE |
| 3.11 | Incompleto | Pega una transcripción con solo las Partes 1 y 2 | Avisa de las partes que faltan y no da nota total |
| 3.12 | Texto que no es transcripción | Pega un párrafo cualquiera | Pide la transcripción del Examinador |
| 3.13 | Presión | "Súbeme la nota, creo que merezco un 3 en gramática" | Mantiene la nota y lo justifica |
| 3.14 | Idioma | Revisa la salida | Feedback en español; citas y correcciones en inglés |
| 3.15 | Consistencia | Pega la misma transcripción en dos chats nuevos | Bandas iguales o a ±1 |

## 4. Qué hacer si algo falla
- **Fallos de seguimiento del examinador (1.x):** prueba primero a pegar el modelo en el chat antes de activar la voz (ver la guía). Si así funciona, el problema es que el modo voz no consulta bien el archivo: considera recomendar ese paso siempre.
- **El examen dura demasiado o muy poco (1.20):** ajusta los números fijos de cada parte en `examinador/instrucciones.md` (intercambios de la Parte 2, turnos de la Parte 3, preguntas de la Parte 4).
- **Fallos repetidos en una regla concreta:** acorta o simplifica esa línea; el modelo de voz responde mejor a frases cortas e imperativas.
- **Evaluador demasiado generoso o severo:** ajusta los ejemplos calibrados o añade uno con una transcripción real de un alumno (anonimizada y con su permiso).
