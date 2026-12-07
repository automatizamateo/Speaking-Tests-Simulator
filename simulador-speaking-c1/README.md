# Simulador gratuito de Speaking C1 (estilo LanguageCert IESOL Expert) en ChatGPT

Practica por voz la prueba oral C1 Expert con un examinador que sigue el formato del examen parte a parte y recibe después una nota orientativa y un feedback detallado. Funciona dentro de **ChatGPT con cuenta gratuita**, sin instalar nada.

> **Aviso importante.** Este proyecto **no está afiliado, patrocinado ni respaldado por LanguageCert ni PeopleCert**. Es material de práctica creado por un profesor. Los 10 modelos de examen, el guion del interlocutor y la rúbrica están redactados para este proyecto; solo la estructura del examen sigue la documentación pública de LanguageCert para que la práctica se parezca al examen real. La nota que da el evaluador es una **estimación**, no una nota oficial.

## Para quién es
- Alumnos que preparan el Speaking de **LanguageCert International ESOL C1 (Expert)**.
- Profesores que quieran dar a sus alumnos práctica extra fuera de clase.

## Cómo funciona
Se usan dos Proyectos de ChatGPT:

1. **Examinador.** Eliges un modelo (del 1 al 10, o al azar) y ChatGPT hace de interlocutor por voz durante las cuatro partes. Cada parte tiene un número fijo de preguntas e intercambios para que el examen se acerque a los 15 minutos reales. No corrige ni ayuda; si no respondes a una pregunta, te la repite una vez y sigue. Al acabar te dice, en inglés y en español, que salgas del modo voz y escribas `TRANSCRIPCIÓN`; recibes la conversación completa en un bloque fácil de copiar.
2. **Evaluador.** Pegas la transcripción y recibes la nota por criterio (0-3), la **nota sobre 12** (con una conversión orientativa a 50 y probable aprobado o no), la lista de preguntas sin responder, tres puntos fuertes, tres errores prioritarios con cita literal y corrección, un análisis aproximado de cuánto hablaste en cada parte y un plan de práctica.

| Parte | Duración | Qué haces |
|---|---|---|
| 1 | 3 min | Respondes a 5 preguntas sobre ti y tus ideas |
| 2 | 3 min | Dos situaciones (role-plays) de 3 intercambios cada una: en una empieza el examinador, en la otra empiezas tú |
| 3 | 4 min | Discutes con el examinador seis ideas sobre un tema (7 intercambios) y llegáis a una decisión |
| 4 | 5 min | Hablas 2 minutos sobre un tema (con 30 s para tomar notas) y respondes a 3 preguntas |

## Montaje en 5 minutos
1. Descarga este repositorio (botón verde **Code → Download ZIP**) y descomprímelo.
2. En ChatGPT, crea un proyecto llamado **Examinador C1**. Pega en sus instrucciones el texto de `examinador/instrucciones.md` y sube el archivo `examinador/banco_examenes.md`.
3. Crea otro proyecto llamado **Evaluador C1**. Pega en sus instrucciones el texto de `evaluador/instrucciones.md` y sube `evaluador/rubrica.md` y `evaluador/ejemplos_calibrados.md`.
4. Pon un temporizador de 15 minutos, abre un chat en **Examinador C1**, activa el modo voz y di *"Start"*.

La guía paso a paso, con solución de problemas, está en [`docs/guia_montaje.md`](docs/guia_montaje.md).

## Qué necesitas
- Una cuenta gratuita de ChatGPT con Proyectos y modo voz.
- Papel y bolígrafo (para las notas de la Parte 4) y el temporizador del móvil.
- Unos auriculares con micrófono mejoran mucho el reconocimiento de voz.

## Limitaciones (léelas antes de usarlo)
- **No evalúa pronunciación ni entonación.** El evaluador solo ve texto. El criterio 4 se estima únicamente a partir de la fluidez que se deduce de la transcripción, y el evaluador lo dice.
- **La transcripción automática puede suavizar tus errores.** El reconocimiento de voz a veces corrige palabras o elimina dudas y muletillas, así que la nota puede salir algo más alta que tu nivel real.
- **Los tiempos son aproximados.** El modo voz no tiene reloj: cada parte tiene un número fijo de preguntas e intercambios calculado a partir de los tiempos oficiales. Tú controlas los 20 y 30 segundos de preparación; un temporizador de 15 minutos te ayuda a ver tu ritmo.
- **Todo es por voz.** No hay hojas ni imágenes: en la Parte 3 el examinador te lee en voz alta las seis ideas (puedes pedirle que las repita).
- **El modelo de voz gratuito es pequeño.** A veces puede saltarse una instrucción o inventar algo. Si pasa, consulta la sección de problemas de la guía.
- **Límites de la cuenta gratuita.** El uso de voz y la subida de archivos tienen límites diarios que fija OpenAI y pueden cambiar.
- **La nota principal es sobre 12.** La conversión a la escala de 50, el aprobado y el High Pass son una estimación: LanguageCert no publica cómo hace la conversión.

## Estructura del repositorio
```
README.md
LICENSE
examinador/
  instrucciones.md       instrucciones del proyecto Examinador (pegar)
  banco_examenes.md      los 10 modelos de examen (subir)
evaluador/
  instrucciones.md       instrucciones del proyecto Evaluador (pegar)
  rubrica.md             criterios de evaluación redactados para este proyecto (subir)
  ejemplos_calibrados.md tres transcripciones ficticias evaluadas a distintos niveles (subir)
docs/
  guia_montaje.md        guía para alumnos sin conocimientos técnicos
  plan_pruebas.md        casos de prueba para el profesor
```

## Los 10 modelos
1. Cities and Work · 2. Generations · 3. Food for Thought · 4. On the Move · 5. Time and Work · 6. Healthy Choices · 7. Connections · 8. Smart Machines · 9. Game On · 10. Being Watched

Cada modelo tiene 5 temas con 4 preguntas para la Parte 1, 8 situaciones para la Parte 2, una discusión de seis ideas para la Parte 3 y 3 temas con preguntas de seguimiento para la Parte 4. El examinador elige al azar dentro del modelo, así que puedes repetir un mismo modelo y no será idéntico.

## Fuentes
La estructura, los tiempos y los criterios se basan en documentación pública de LanguageCert: *Qualification Handbook – International ESOL Speaking* (v6.0, 2025) y *Assessing Speaking Performance* (2021). Consulta siempre la información oficial en [languagecert.org](https://www.languagecert.org).

## Licencia
Contenido original bajo [Creative Commons Atribución-CompartirIgual 4.0 (CC BY-SA 4.0)](LICENSE). Puedes usarlo, adaptarlo y compartirlo citando la fuente y manteniendo la misma licencia. Las marcas LanguageCert y PeopleCert pertenecen a sus titulares.
