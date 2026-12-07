# Simuladores gratuitos de exámenes de Speaking en ChatGPT

Practica por voz la prueba oral de un examen oficial de inglés con un examinador que sigue el formato parte a parte, y recibe después una nota orientativa y un feedback detallado. Funciona dentro de **ChatGPT con cuenta gratuita**, sin instalar nada.

> **Aviso importante.** Este proyecto **no está afiliado, patrocinado ni respaldado por LanguageCert, PeopleCert, Cambridge University Press & Assessment ni Cambridge English**. Es material de práctica creado por un profesor. Los modelos de examen, los guiones, las fotos y las rúbricas están redactados para este proyecto; solo la estructura de cada examen sigue la documentación pública oficial, para que la práctica se parezca al examen real. Las notas que da el evaluador son **estimaciones**, no notas oficiales.

## Empieza aquí

| Si quieres… | Ve a… |
|---|---|
| Montar el simulador y hacer tu primer examen | [Guía de montaje paso a paso](docs/guia_montaje.md) |
| Saber cómo es el simulador de LanguageCert C1 | [`languagecert-c1/`](languagecert-c1/README.md) |
| Saber cómo es el simulador de Cambridge B2 First | [`cambridge-b2-first/`](cambridge-b2-first/README.md) |
| Abrir el cuaderno de fotos de B2 First durante el examen | [Cuaderno del candidato](cambridge-b2-first/candidato/hojas_candidato.md) |
| Resolver un problema durante el examen | [Si algo va mal](docs/guia_montaje.md#si-algo-va-mal) |
| Probar o adaptar el material (profesores) | [Para profesores](#para-profesores) |

## Exámenes disponibles

| Examen | Nivel | Carpeta | Duración | Nota | Material extra |
|---|---|---|---|---|---|
| LanguageCert International ESOL Expert (Speaking) | C1 | [`languagecert-c1/`](languagecert-c1/README.md) | ~15 min | Sobre 12 | Ninguno: todo es por voz |
| Cambridge B2 First (Speaking) | B2 | [`cambridge-b2-first/`](cambridge-b2-first/README.md) | ~14 min | Sobre 20 | Cuaderno del candidato con fotos, abierto en otra pantalla |

Cada examen tiene **10 modelos** distintos. El detalle de las partes, las adaptaciones y la nota de cada uno está en el README de su carpeta.

## Cómo funciona (igual en los dos exámenes)

Cada examen usa dos Proyectos de ChatGPT:

1. **Examinador.** Eliges un modelo (del 1 al 10, o al azar) y ChatGPT hace de examinador por voz durante las cuatro partes. Cada parte tiene un número fijo de preguntas e intercambios para acercarse a la duración real. No corrige ni ayuda; si no respondes a una pregunta, te la repite una vez y sigue. Al acabar te dice, en inglés y en español, que salgas del modo voz y escribas `TRANSCRIPCIÓN`; recibes la conversación completa en un bloque fácil de copiar.
2. **Evaluador.** Pegas la transcripción y recibes la nota por criterio, una nota total con una conversión orientativa a la escala oficial, la lista de preguntas sin responder, tres puntos fuertes, tres errores prioritarios con cita literal y corrección, un análisis aproximado de cuánto hablaste en cada parte y un plan de práctica.

En resumen:

```
Examinador (voz)  →  escribes TRANSCRIPCIÓN  →  copias el bloque  →  Evaluador (texto)  →  nota y feedback
```

Los nombres de archivo, el formato de la transcripción y el de la evaluación son iguales en los dos exámenes, salvo donde el examen obliga a cambiarlos.

## Montaje rápido

1. Descarga este repositorio (botón verde **Code → Download ZIP**) y descomprímelo.
2. Elige la carpeta del examen. En ChatGPT, crea un proyecto **Examinador** y pega en sus instrucciones el texto de `<examen>/examinador/instrucciones.md`; sube `<examen>/examinador/banco_examenes.md`.
3. Crea un proyecto **Evaluador**, pega `<examen>/evaluador/instrucciones.md` y sube `<examen>/evaluador/rubrica.md` y `<examen>/evaluador/ejemplos_calibrados.md`.
4. Pon un temporizador, abre un chat en el Examinador, activa el modo voz y di *"Start"*. En B2 First, abre antes el cuaderno del candidato.

| Proyecto de ChatGPT | Se pega en las instrucciones | Se sube como archivo |
|---|---|---|
| Examinador | `examinador/instrucciones.md` | `examinador/banco_examenes.md` |
| Evaluador | `evaluador/instrucciones.md` | `evaluador/rubrica.md` y `evaluador/ejemplos_calibrados.md` |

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
- **El modelo de voz gratuito es pequeño.** A veces puede saltarse una instrucción o inventar algo. Si pasa, consulta la [sección de problemas de la guía](docs/guia_montaje.md#si-algo-va-mal).
- **Límites de la cuenta gratuita.** El uso de voz y la subida de archivos tienen límites diarios que fija OpenAI y pueden cambiar.

## Para profesores

- **Antes de dárselo a los alumnos**, pasa el plan de pruebas de cada examen en una cuenta gratuita: [LanguageCert C1](languagecert-c1/plan_pruebas.md) · [Cambridge B2 First](cambridge-b2-first/plan_pruebas.md).
- **A los alumnos** basta con darles el enlace a este repositorio y a la [guía de montaje](docs/guia_montaje.md).
- **Fotos de B2 First.** Las 40 fotos del cuaderno están en [`cambridge-b2-first/candidato/img/`](cambridge-b2-first/candidato/img/). Si quieres rehacer alguna, la descripción y el texto para generarla están en [`fotos.md`](cambridge-b2-first/candidato/fotos.md); las normas de nombre y formato, en el [LEEME de la carpeta](cambridge-b2-first/candidato/img/LEEME.md).
- **Qué archivo hace qué** está explicado en el README de cada examen y en el mapa de abajo.

## Estructura del repositorio

```
README.md                    esta página
LICENSE                      licencia CC BY-SA 4.0
docs/
  guia_montaje.md            guía paso a paso para alumnos, con solución de problemas
languagecert-c1/
  README.md                  ficha del examen: partes, adaptaciones, nota, modelos
  examinador/
    instrucciones.md         instrucciones del proyecto Examinador (pegar)
    banco_examenes.md        los 10 modelos de examen (subir)
  evaluador/
    instrucciones.md         instrucciones del proyecto Evaluador (pegar)
    rubrica.md               criterios de evaluación redactados para este proyecto (subir)
    ejemplos_calibrados.md   tres transcripciones ficticias evaluadas (subir)
  plan_pruebas.md            casos de prueba para el profesor
cambridge-b2-first/
  README.md                  ficha del examen: partes, adaptaciones, nota, modelos
  examinador/
    instrucciones.md         (pegar)
    banco_examenes.md        los 10 modelos, con las descripciones internas de las fotos (subir)
  evaluador/
    instrucciones.md         (pegar)
    rubrica.md               (subir)
    ejemplos_calibrados.md   (subir)
  candidato/
    README.md                qué hay en esta carpeta y para quién es
    hojas_candidato.md       índice del cuaderno del candidato
    cuaderno/pagina_01.md…   una página por modelo (10 páginas)
    fotos.md                 descripciones y textos para generar las 40 fotos (profesor)
    img/                     las 40 fotos del cuaderno
      LEEME.md               nombres y formato de las fotos
  plan_pruebas.md            casos de prueba para el profesor
```

**Leyenda:** *(pegar)* = se copia su texto en las instrucciones del proyecto de ChatGPT · *(subir)* = se sube como archivo al proyecto. Lo demás no se sube a ChatGPT.

## Licencia

Contenido original bajo [Creative Commons Atribución-CompartirIgual 4.0 (CC BY-SA 4.0)](LICENSE). Puedes usarlo, adaptarlo y compartirlo citando la fuente y manteniendo la misma licencia. LanguageCert, PeopleCert, Cambridge English y B2 First son marcas de sus respectivos titulares.
