# MNM/ — sitio de MNM Trío

## Qué es
Sitio estático de **MNM Trío** (jazz rock fusión, Córdoba): música, videos, rider técnico y contrataciones. Sin framework: HTML + `assets/`.

## Dónde vive y qué se publica
| Qué | Dónde |
|---|---|
| Página principal | `index.html` |
| Rider técnico | `rider-tecnico-mnm.html` (+ `.pdf` y vista previa `.png`) |
| Recursos | `assets/` (`images/` hero, members, gallery, press; `audio/`, `video/`, `branding/`; ver `assets/README.md`) |
| Dossier | `Dossier MNM.pdf` y `downloads/` |
| Despliegue | `netlify.toml` (publica la raíz `.`, sin comando de build) → Netlify |
| Referencias | `docs/reference/` |

## Qué NO tocar
- Audio, video y PDFs son pesados: trabajar con nombres y metadatos, no abrirlos.
- Es un proyecto aparte de la escuela: no mezclar con `JNGUITARRA_V2`.

## Cómo probar
Abrir `index.html` en el navegador o servir la carpeta con cualquier servidor estático.
