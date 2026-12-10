# Imágenes de prueba — Fetal Medical Bolivia

Ecografías reales para demostrar las redes de IA del sistema y su filtro de
entrada, en obstetricia y en ginecología.

| Carpeta | Qué hay |
|---|---|
| [`GUION_DEMO.md`](GUION_DEMO.md) | **Guion paso a paso** de la demostración: qué subir, dónde, y qué debe salir |
| [`demo/`](demo/) | Las 9 imágenes del guion (01–09), con tamaño de píxel en `LEEME_DEMO.txt` |
| [`demo/10_pruebas_de_rechazo/`](demo/10_pruebas_de_rechazo/) | Imágenes que el sistema **no** analiza (A–M): borrosas, pixeladas, diminutas, documento, pantalla u opción equivocada |
| [`muestras/`](muestras/) | **93 ecografías clasificadas** con su README: |
| `muestras/obstetricia/` | Plano anatómico (6 planos), biometría (cabeza, abdomen, fémur, tórax), anomalías cerebrales (4 familias, 15 patologías), ángulo de progresión intraparto |
| `muestras/ginecologia/` | Masa ovárica (8 tipos, incluido carcinoma), ovario poliquístico (normal, folículo dominante, poliquístico), mioma uterino |
| `muestras/otras/` | No es ecografía; ecografías subidas en la pantalla equivocada |
| `muestras/baja_calidad/` | Borrosas, pixeladas y diminutas, de obstetricia y de ginecología |

Cada muestra de `muestras/` se pasó por el servicio de IA en vivo: **93 de 93**
dan la respuesta esperada (`muestras/resultados.csv`, 09/12/2026). Se eligieron
imágenes en que la red acierta: muestran **qué hace** cada red. **Cuánto
acierta** está en `muestras/README.md`, medido con cientos o miles de imágenes
no vistas.

Las credenciales de acceso **no** están en este repositorio (es público).

Origen: bases públicas (FETAL_PLANES_DB, HC18, FOCUS, Multicentre Fetal
Biometry, Fetal Brain Abnormalities, IUGC MICCAI 2024, MMOTU, Borna et al.
2025, miomas de Mendeley Data, Imagenette). Uso académico según la licencia
de cada base; detalle en `muestras/README.md`.
