# CV Analyzer 📄

Sitio personal de análisis de CV con mirada de reclutador senior
(10 años de experiencia): diagnóstico puntuado y 5 versiones del CV
listas para postular, una por rubro.

👉 **Ver online:** https://traderxael.github.io/cv-analyzer/

## Qué incluye

- **Diagnóstico de reclutador senior** con puntuación desglosada y
  problemas detectados con su solución.
- **5 CVs de 1 página, uno por rubro**, en DOCX descargable desde la
  propia página: bullets cuantificados, habilidades categorizadas y
  palabras clave que pasan ATS.
- **Tips de entrevista** y un plan semanal de postulación (qué aplicar
  cada día y con qué variante de CV).

## Variantes por rubro

| Archivo en `cv-variants/` | Rubro |
|---|---|
| `CV_Retail_Aseo.docx` | Retail / aseo |
| `CV_Bodega_Logistica.docx` | Bodega / logística |
| `CV_Atencion_Cliente.docx` | Atención al cliente |
| `CV_Industrial_Minero.docx` | Industrial / minero |
| `CV_Comida_Rapida.docx` | Comida rápida |

## Estructura

- `index.html` — la página completa (HTML/CSS/JS en un solo archivo,
  sin build, con modo claro/oscuro según el sistema).
- `cv-variants/` — los 5 DOCX enlazados desde la página.
- `assets/` — DOCX de respaldo (`CV_Axael_Retail_Aseo.docx`).

## Publicación

GitHub Pages sirve la raíz del repo tal cual. No hay paso de build:
editar `index.html` y pushear es suficiente para publicar.
