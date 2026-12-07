# Guía de montaje para alumnos

Esta guía es para ti aunque nunca hayas configurado nada en ChatGPT. Solo tendrás que hacerlo **una vez**; después basta con abrir un chat y hablar.

Tiempo: unos 10 minutos. Necesitas un ordenador para el montaje (después puedes usar el móvil).

> Los nombres de los botones de ChatGPT cambian a veces. Si no encuentras uno exactamente con el nombre que pone aquí, busca uno parecido en el mismo sitio.

---

## Paso 0. Antes de empezar
- Ten una **cuenta gratuita de ChatGPT** e inicia sesión en [chatgpt.com](https://chatgpt.com).
- **Descarga los archivos** de este repositorio: en la página principal de GitHub pulsa el botón verde **Code** y luego **Download ZIP**. Descomprime el ZIP (doble clic en Mac; clic derecho → *Extraer todo* en Windows).
- Vas a usar 5 archivos de la carpeta descomprimida:

| Archivo | Qué haces con él |
|---|---|
| `examinador/instrucciones.md` | Copias su texto y lo pegas |
| `examinador/banco_examenes.md` | Lo subes |
| `evaluador/instrucciones.md` | Copias su texto y lo pegas |
| `evaluador/rubrica.md` | Lo subes |
| `evaluador/ejemplos_calibrados.md` | Lo subes |

> **Límite de subidas.** La cuenta gratuita permite subir pocos archivos al día (en el momento de escribir esta guía, 3). Este montaje usa exactamente 3 subidas. Si ese día ya has subido otro archivo a ChatGPT, puede que tengas que terminar el Evaluador al día siguiente.

Para copiar el texto de un archivo `.md`: ábrelo con el Bloc de notas (Windows) o TextEdit (Mac), selecciona todo (Ctrl+A / Cmd+A) y copia (Ctrl+C / Cmd+C).

---

## Paso 1. Crear el proyecto Examinador
1. En la barra lateral izquierda de ChatGPT, pulsa **Nuevo proyecto** (o *New project*).
2. Ponle de nombre **Examinador C1** y créalo.
3. Dentro del proyecto, busca **Instrucciones** (puede estar en el icono de ajustes o en los tres puntos del proyecto).
4. Abre `examinador/instrucciones.md`, copia **todo** el texto y pégalo en las instrucciones. Guarda.
5. Busca **Añadir archivos** (o *Files* / *Add files*) y sube `examinador/banco_examenes.md`.

## Paso 2. Crear el proyecto Evaluador
1. Crea otro proyecto llamado **Evaluador C1**.
2. Pega en sus instrucciones todo el texto de `evaluador/instrucciones.md`. Guarda.
3. Sube `evaluador/rubrica.md` y `evaluador/ejemplos_calibrados.md`.

¡Ya está montado!

---

## Cómo hacer un examen
1. **Prepárate:** sitio tranquilo, auriculares con micrófono si tienes, papel y bolígrafo, y el temporizador del móvil a mano. **Pon un temporizador de 15 minutos** al empezar la Parte 1: es lo que dura el examen real y te ayuda a notar si vas rápido o lento.
2. Abre el proyecto **Examinador C1** y empieza un **chat nuevo dentro del proyecto**.
3. Pulsa el botón de **voz** (el icono de la onda de sonido junto al cuadro de texto) y di: *"Start"*.
4. El examinador te dirá que hay diez modelos y te preguntará si quieres elegir un número del 1 al 10 o que elija él al azar. Luego te pedirá tu nombre. Después di *"ready"*.
5. Haz el examen como si fuera real. Algunos consejos:
   - **Parte 3:** el examinador lee en voz alta seis ideas. Puedes apuntarlas y pedir *"Could you repeat number four, please?"*. Cuando te diga que tienes 20 segundos, piensa y luego di *"I'm ready"*.
   - **Parte 2:** cada situación dura dos o tres intercambios. El examinador pondrá objeciones: no busques cerrar la situación en una frase, negocia.
   - **Parte 4:** cuando te dé el tema, toma notas en papel 30 segundos y di *"I'm ready"*. Cuando te diga *"you can begin now"*, habla unos 2 minutos. Al terminar, di *"That's all"*. Si acabas muy pronto, el examinador te dirá *"Can you say a bit more about that?"*: sigue hablando.
   - **Responde siempre algo.** Si no contestas o esquivas una pregunta, el examinador te la repetirá una vez y después seguirá sin comentarlo. Las preguntas sin respuesta bajan la nota en la evaluación.
6. Al final el examinador te dirá, en inglés y después en español, lo que tienes que hacer: **sal del modo voz** (botón de cerrar o colgar la voz).
7. **Escribe** en el chat la palabra **TRANSCRIPCIÓN** y envíala (por texto, no por voz).
8. Aparecerá un bloque con toda la conversación. Pulsa el botón **Copiar** (*Copy*) de la esquina del bloque. Si el bloque se corta, escribe **CONTINUAR** y copia también el siguiente.

## Cómo obtener tu evaluación
1. Abre el proyecto **Evaluador C1** y empieza un chat nuevo.
2. Pega la transcripción y envíala.
3. Recibirás tu nota por criterio y la nota sobre 12 (con una conversión orientativa a la escala de 50), las preguntas que no respondiste, tus puntos fuertes, tus errores prioritarios, un análisis aproximado de cuánto hablaste en cada parte y un plan de práctica.
4. Puedes hacerle preguntas sobre la evaluación, por ejemplo: *"¿Cómo puedo mejorar la Parte 3?"*.

> Recuerda: la nota es orientativa. El evaluador no puede oírte, así que no puntúa tu pronunciación.

---

## Si algo va mal

| Problema | Qué hacer |
|---|---|
| El examinador inventa preguntas o no sigue el examen | Empieza un chat nuevo en el proyecto. Si se repite, abre `banco_examenes.md`, copia el modelo que quieres (desde `## MODEL X` hasta el siguiente `---`), pégalo en el chat, envíalo y después activa la voz y di *"Start"*. |
| El examinador lee en voz alta notas como "Stance" o "Challenge" | Es un fallo del modelo de voz. Ignóralo y continúa; avisa a tu profesor. |
| El examinador te corrige o te da consejos durante el examen | Di *"Please continue with the test."* |
| El examinador lee los títulos de los diez modelos | Di directamente el número que quieres. Avisa a tu profesor. |
| Respondes en español sin querer | El examinador te pedirá que lo digas en inglés. Repite en inglés. |
| El modo voz se corta o dice que has llegado al límite | La cuenta gratuita tiene un límite diario de voz. Puedes escribir *TRANSCRIPCIÓN* igualmente para guardar lo hecho y terminar otro día con un chat nuevo. |
| La transcripción no aparece o sale resumida | Escribe: *"TRANSCRIPCIÓN. Copy every turn word for word, without summarising."* |
| El Evaluador pide que pegues una transcripción | Asegúrate de pegar el bloque completo, incluida la cabecera *C1 SPEAKING PRACTICE - TRANSCRIPT*. |
| No encuentro dónde poner las instrucciones del proyecto | Abre el proyecto y busca un icono de ajustes, los tres puntos o un texto como *Instrucciones* / *Instructions* en la parte superior. |
