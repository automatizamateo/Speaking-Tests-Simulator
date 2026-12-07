# Simuladores gratuitos de exámenes de Speaking en ChatGPT

Practica por voz la prueba oral de un examen oficial de inglés con un examinador que sigue el formato parte a parte, y recibe después una nota orientativa y un feedback detallado. Funciona dentro de **ChatGPT con cuenta gratuita**, sin instalar nada.

> **Aviso importante.** Este proyecto **no está afiliado, patrocinado ni respaldado por LanguageCert, PeopleCert, Cambridge University Press & Assessment ni Cambridge English**. Es material de práctica creado por un profesor. Los modelos de examen, los guiones, las fotos y las rúbricas están redactados para este proyecto; solo la estructura de cada examen sigue la documentación pública oficial, para que la práctica se parezca al examen real. Las notas que da el evaluador son **estimaciones**, no notas oficiales.

## Exámenes disponibles

| Examen | Nivel | Carpeta | Duración | Material extra |
|---|---|---|---|---|
| LanguageCert International ESOL Expert (Speaking) | C1 | [`languagecert-c1/`](languagecert-c1/) | ~15 min | Ninguno: todo es por voz |
| Cambridge B2 First (Speaking) | B2 | [`cambridge-b2-first/`](cambridge-b2-first/) | ~14 min | Cuaderno del candidato con fotos, abierto en otra pantalla |

## Cómo funciona (igual en los dos exámenes)
Cada examen usa dos Proyectos de ChatGPT:

1. **Examinador.** Eliges un modelo (del 1 al 10, o al azar) y ChatGPT hace de examinador por voz durante las cuatro partes. Cada parte tiene un número fijo de preguntas e intercambios para acercarse a la duración real. No corrige ni ayuda; si no respondes a una pregunta, te la repite una vez y sigue. Al acabar te dice, en inglés y en español, que salgas del modo voz y escribas `TRANSCRIPCIÓN`; recibes la conversación completa en un bloque fácil de copiar.
2. **Evaluador.** Pegas la transcripción y recibes la nota por criterio, una nota total con una conversión orientativa a la escala oficial, la lista de preguntas sin responder, tres puntos fuertes, tres errores prioritarios con cita literal y corrección, un análisis aproximado de cuánto hablaste en cada parte y un plan de práctica.

Los nombres de archivo, el formato de la transcripción y el de la evaluación son iguales en los dos exámenes, salvo donde el examen obliga a cambiarlos.

## Montaje rápido
1. Descarga este repositorio (botón verde **Code → Download ZIP**) y descomprímelo.
2. Elige la carpeta del examen. En ChatGPT, crea un proyecto **Examinador** y pega en sus instrucciones el texto de `<examen>/examinador/instrucciones.md`; sube `<examen>/examinador/banco_examenes.md`.
3. Crea un proyecto **Evaluador**, pega `<examen>/evaluador/instrucciones.md` y sube `<examen>/evaluador/rubrica.md` y `<examen>/evaluador/ejemplos_calibrados.md`.
4. Pon un temporizador, abre un chat en el Examinador, activa el modo voz y di *"Start"*. En B2 First, abre antes el cuaderno del candidato.

La guía paso a paso, con solución de problemas, está en [`docs/guia_montaje.md`](docs/guia_montaje.md). Cada examen ocupa 3 subidas de archivo, el límite diario actual de la cuenta gratuita: si montas los dos, hazlo en días distintos.

## Qué necesitas
- Una cuenta gratuita de ChatGPT con Proyectos y modo voz.
- Unos auriculares con micrófono: mejoran mucho el reconocimiento de voz.
- Papel, bolígrafo y el temporizador del móvil.
- Para B2 First, una segunda pantalla (ordenador o tablet) para el cuaderno del candidato si haces el examen en el móvil.

## Limitaciones comunes (léelas antes de usarlo)
- **No evalúa la pronunciación.** El evaluador solo ve texto y lo dice siempre.
- **La transcripción automática puede suavizar tus errores.** El reconocimiento de voz a veces corrige palabras o elimina dudas y muletillas, así que la nota puede salir algo más alta que tu nivel real.
- **Los tiempos son aproximados.** El modo voz no tiene reloj: cada parte tiene un número fijo de preguntas e intercambios calculado a partir de los tiempos oficiales.
- **El modelo de voz gratuito es pequeño.** A veces puede saltarse una instrucción o inventar algo. Si pasa, consulta la sección de problemas de la guía.
- **Límites de la cuenta gratuita.** El uso de voz y la subida de archivos tienen límites diarios que fija OpenAI y pueden cambiar.

---

## LanguageCert International ESOL C1 (Expert)

| Parte | Duración | Qué haces |
|---|---|---|
| 1 | 3 min | Respondes a 5 preguntas sobre ti y tus ideas |
| 2 | 3 min | Dos situaciones (role-plays) de 3 intercambios cada una: en una empieza el examinador, en la otra empiezas tú |
| 3 | 4 min | Discutes con el examinador seis ideas sobre un tema (7 intercambios) y llegáis a una decisión |
| 4 | 5 min | Hablas 2 minutos sobre un tema (con 30 s para tomar notas) y respondes a 3 preguntas |

**Adaptaciones.** Todo es por voz: no hay hojas ni imágenes, y en la Parte 3 el examinador te lee en voz alta las seis ideas (puedes pedirle que las repita). Tú controlas los 20 y 30 segundos de preparación.

**Nota.** Cuatro criterios de 0 a 3, **nota sobre 12**. El criterio de pronunciación, entonación y fluidez se estima solo a partir de la fluidez. La conversión a la escala de 50, el aprobado y el High Pass son una estimación: LanguageCert no publica cómo hace la conversión.

**Los 10 modelos:** 1. Cities and Work · 2. Generations · 3. Food for Thought · 4. On the Move · 5. Time and Work · 6. Healthy Choices · 7. Connections · 8. Smart Machines · 9. Game On · 10. Being Watched. Cada uno tiene 5 temas con 4 preguntas para la Parte 1, 8 situaciones para la Parte 2, una discusión de seis ideas para la Parte 3 y 3 temas para la Parte 4; el examinador elige al azar dentro del modelo.

**Fuentes:** *Qualification Handbook – International ESOL Speaking* (v6.0, 2025) y *Assessing Speaking Performance* (2021), de LanguageCert. Información oficial en [languagecert.org](https://www.languagecert.org).

---

## Cambridge B2 First

| Parte | Duración real (pareja) | Qué haces en el simulador |
|---|---|---|
| 1 | 2 min | Dices de dónde eres y respondes a 4 preguntas sobre ti |
| 2 | 4 min | Hablas 1 minuto comparando tus dos fotos y contestando la pregunta del cuaderno; escuchas a Sam hablar de sus fotos y respondes una pregunta corta sobre ellas |
| 3 | 4 min | Discutes con Sam una pregunta con cinco ideas (unos 2 min) y tenéis 1 minuto para decidir |
| 4 | 4 min | Respondes a 5 preguntas sobre el tema de la Parte 3; en dos de ellas contesta primero Sam y tú reaccionas |

**Adaptaciones.**
- **Fotos.** El modelo de voz no puede enseñar imágenes. Tienes abierto en otra pantalla el **cuaderno del candidato** (`cambridge-b2-first/candidato/hojas_candidato.md`), con una página por modelo: tus fotos, las de Sam y la tarea de la Parte 3. Tras elegir modelo, el examinador te dice qué página abrir y espera a que digas *"ready"*. El examinador conoce las fotos por descripciones internas que nunca lee en voz alta.
- **Pareja.** El examen real se hace en pareja. Aquí ChatGPT hace de examinador y también de tu compañero, **Sam**. Antes de hablar como Sam dice *"Sam speaking."* y al volver a ser examinador, *"Examiner speaking."*. Sam habla a nivel B2, interviene poco, te pide tu opinión, a veces no está de acuerdo y nunca resuelve la tarea por ti. En los modelos 1-5 empiezas tú la Parte 2; en los 6-10 empieza Sam.
- **Lo que se ha quitado:** la pregunta corta que el examinador hace a tu compañero sobre tus fotos, porque no evalúa nada tuyo. Todo lo que tú harías en el examen real se mantiene.

**Nota.** Gramática y vocabulario, Organización del discurso, Comunicación interactiva y Valoración global, de 0 a 5: **nota sobre 20**. La pronunciación aparece como **"No valorable"** y no cuenta. La conversión a la escala Cambridge (160 = B2) es una estimación orientativa, **solo de la prueba de Speaking**: el resultado real de B2 First es la media de todas las pruebas.

**Las fotos no vienen incluidas todavía**: `cambridge-b2-first/candidato/fotos.md` tiene, para cada una de las 40 fotos, una descripción y un texto listo para generarla con una herramienta de imágenes. Hasta que estén en `candidato/img/`, el cuaderno muestra huecos.

**Los 10 modelos:** 1. Around Where You Live · 2. Working Life · 3. Science and Discovery · 4. Getting Around · 5. Clothes and Style · 6. Staying Healthy · 7. Arts and Creativity · 8. Money and Saving · 9. The Natural World · 10. Technology at Home. Cada uno tiene 3 categorías con 4 preguntas para la Parte 1, dos tareas de fotos, una tarea en pareja y 5 preguntas para la Parte 4.

**Fuentes:** *B2 First* y *B2 First for Schools Sample Tests* y *Assessing Speaking Performance – Level B2*, de Cambridge English. Información oficial en [cambridgeenglish.org](https://www.cambridgeenglish.org).

---

## Estructura del repositorio
```
README.md
LICENSE
docs/
  guia_montaje.md            guía para alumnos sin conocimientos técnicos
languagecert-c1/
  examinador/
    instrucciones.md         instrucciones del proyecto Examinador (pegar)
    banco_examenes.md        los 10 modelos de examen (subir)
  evaluador/
    instrucciones.md         instrucciones del proyecto Evaluador (pegar)
    rubrica.md               criterios de evaluación redactados para este proyecto (subir)
    ejemplos_calibrados.md   tres transcripciones ficticias evaluadas (subir)
  plan_pruebas.md            casos de prueba para el profesor
cambridge-b2-first/
  examinador/
    instrucciones.md         (pegar)
    banco_examenes.md        los 10 modelos, con las descripciones internas de las fotos (subir)
  evaluador/
    instrucciones.md         (pegar)
    rubrica.md               (subir)
    ejemplos_calibrados.md   (subir)
  candidato/
    hojas_candidato.md       índice del cuaderno del candidato
    cuaderno/pagina_01.md…   una página por modelo
    fotos.md                 descripciones y textos para generar las 40 fotos (profesor)
    img/                     las fotos generadas
  plan_pruebas.md            casos de prueba para el profesor
```

## Licencia
Contenido original bajo [Creative Commons Atribución-CompartirIgual 4.0 (CC BY-SA 4.0)](LICENSE). Puedes usarlo, adaptarlo y compartirlo citando la fuente y manteniendo la misma licencia. LanguageCert, PeopleCert, Cambridge English y B2 First son marcas de sus respectivos titulares.
