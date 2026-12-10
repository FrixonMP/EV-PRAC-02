# EV-PRAC-02 — Evaluación parcial de las unidades I y II

* **Estudiante:** Frixon Fernando Moran Pilaguano
* **Asignatura:** Ingeniería de Requerimientos (ISR-401) — Cuarto nivel, Paralelo A
* **Docente:** Prof. Gleiston C. Guerrero-Ulloa, PhD
* **Fecha de cierre:** Miércoles 9 de diciembre de 2026, 23:59

## Estructura de archivos 

```text
EV-PRAC-02/
├── evidencias/
│   ├── hoja-01.jpg
│   ├── hoja-02.jpg
│   ├── hoja-03.jpg
│   ├── hoja-04.jpg
│   ├── hoja-05.jpg
│   └── hoja-06.jpg
├── main.tex
├── main.pdf
└── README.md
```

## Instrucciones de compilación (`main.tex` -> `main.pdf`)

El documento principal `main.tex` está escrito en LaTeX estándar con codificación UTF-8 y no requiere BibTeX ni archivos externos adicionales.

* **Compilador:** `pdflatex` (distribución TeX Live / MiKTeX).
* **Archivo principal:** `main.tex`
* **Archivo generado:** `main.pdf`
* **Dependencias / paquetes LaTeX utilizados:** `geometry`, `inputenc` (`utf8`), `fontenc` (`T1`), `lmodern`, `babel` (`spanish`), `amsmath`, `booktabs`, `tabularx`, `array`, `xcolor` (`table`), `fancyhdr`, `lastpage`, `enumitem`.

### Orden de comandos para compilar

Desde la terminal, ubicado dentro de la carpeta `EV-PRAC-02/`, ejecutar `pdflatex` dos veces para resolver correctamente el contador total de páginas (`\pageref{LastPage}`):

```bash
cd EV-PRAC-02
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

## Declaración de uso de Inteligencia Artificial

* **Herramienta y versión:** Google Gemini (modelo Gemini 3 Flash, interfaz web/móvil, versión de diciembre de 2026).
* **Finalidad del uso:** Únicamente revisión ortográfica de forma y corrección de errores de compilación LaTeX.
* **Forma de verificación:** Cotejo directo línea por línea del código `main.tex` y del `main.pdf` compilado frente a las fotografías originales almacenadas en `evidencias/` (`hoja-01.jpg` a `hoja-06.jpg`), verificando compilación limpia con `pdflatex` y ausencia de desbordamientos.
