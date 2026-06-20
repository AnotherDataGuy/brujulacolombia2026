# Brújula de decisión Colombia 2026

**Brújula de decisión Colombia 2026** es una aplicación web interactiva pensada como herramienta de reflexión política individual. Su objetivo no es predecir el voto ni recomendar un candidato, sino ayudar a una persona a ordenar sus criterios de decisión frente a dilemas políticos, sociales e institucionales relevantes para Colombia.

La aplicación funciona como un quiz exploratorio: la persona responde una serie de preguntas sobre temas concretos, luego asigna peso a las dimensiones que más le importan y finalmente recibe una lectura explicada de sus resultados.

## Qué hace la aplicación

La app propone un recorrido en tres momentos:

1. **Preguntas temáticas**
   El usuario responde dilemas sobre temas como pobreza, seguridad, economía, tierra, instituciones, salud, valores y ambiente.

2. **Ponderación personal**
   Al final del quiz, el usuario reparte puntos entre los temas según la importancia que tuvieron para su decisión. Esta ponderación se realiza después de responder para reducir el riesgo de anclaje.

3. **Resultados explicados**
   La aplicación muestra una lectura por tema, una lectura ponderada según las prioridades declaradas y algunos indicadores sobre la forma de decidir.

## Características principales

* Aplicación estática en HTML, CSS y JavaScript.
* No requiere backend.
* No requiere base de datos.
* Puede publicarse directamente con GitHub Pages.
* Funciona en el navegador.
* Incluye resultados inmediatos.
* Incluye modo de simulación.
* Las respuestas se calculan localmente en el navegador.

## Privacidad

La aplicación no envía ni guarda respuestas. Todo el cálculo se realiza en el navegador del usuario.

Si la página se publica en una plataforma externa como GitHub Pages, dicha plataforma puede conservar registros técnicos básicos de visita, como ocurre con cualquier sitio web público.

## Advertencia metodológica

Esta herramienta no es una encuesta científica, una predicción electoral ni una recomendación de voto. Es un instrumento exploratorio de reflexión personal.

Los resultados deben leerse como una ayuda para ordenar criterios, identificar tensiones y facilitar la discusión, no como una verdad definitiva sobre la identidad política de una persona.

## Cómo publicar en GitHub Pages

La forma más simple de publicar esta aplicación es:

1. Crear un repositorio en GitHub.
2. Renombrar el archivo principal como `index.html`.
3. Subir `index.html`, `README.md` y opcionalmente `.nojekyll`.
4. Activar GitHub Pages desde `Settings > Pages`.
5. Seleccionar la rama `main` y la carpeta `/root`.

La página quedará disponible en una URL del tipo:

```text
https://usuario.github.io/nombre-del-repositorio/
```

## Estructura del repositorio

```text
.
├── index.html
├── README.md
└── .nojekyll
```

## Tecnologías utilizadas

* HTML
* CSS
* JavaScript
* GitHub Pages

## Estado del proyecto

Prototipo funcional de una herramienta de reflexión política interactiva.
