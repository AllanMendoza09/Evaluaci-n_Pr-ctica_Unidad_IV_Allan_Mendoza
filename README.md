# Evaluación Práctica — Unidad IV — Paralelo B
###Ingeniería de Requisitos (ISR-401) · UTEQ

**Estudiante:** Mendoza Palma Allan Jeremy
**Asignatura:** Ingeniería de Requisitos (ISR-401)
**Docente:** Ing. Gleiston Guerrero, Mg.
**Caso práctico:** Sistema de Reserva de Citas Médicas
**Modalidad:** Individual, en clase, con repositorio

---

##Descripción

Este repositorio contiene el desarrollo de la **Prueba Práctica de la Unidad IV** (Validación, Gestión, Herramientas y Estándares de Requisitos), aplicada sobre el caso *Sistema de Reserva de Citas Médicas*. El documento entregable se redacta en **LaTeX** y se compila a **PDF**, incluyendo los modelos UML (clases, actividades y máquina de estados), la verificación cruzada entre modelos y la especificación de requisitos con esquema de atributos, siguiendo los estándares ISO/IEC/IEEE 29148:2018 e ISO/IEC 25010:2023.

##Estructura del repositorio

```
.
├── EVALUACION_PRACTICA_U4_ALLAN_MENDOZA.tex   # Archivo fuente principal (LaTeX)
├── EVALUACION_PRACTICA_U4_ALLAN_MENDOZA.pdf   # PDF compilado (entregable final)
├── Captura_Resumen_Evaluacion_ALLAN_MENDOZA.png   # Captura del resumen del cuestionario (SGA)
├── Captura_Intento_Evaluacion_ALLAN_MENDOZA.png   # Captura del intento/evaluación (SGA)
└── README.md                                   # Este archivo
```

> El archivo principal **no requiere** un archivo `.bib` externo: no utiliza `\bibliography{}` ni citas cruzadas, por lo que **no es necesario ejecutar `bibtex`** para obtener el PDF completo.

## ⚙️ Dependencias

Para compilar el documento se necesita una distribución de LaTeX completa (recomendado: **TeX Live** en Linux/macOS o **MiKTeX** en Windows) que incluya los siguientes paquetes:

| Paquete | Uso |
|---|---|
| `inputenc`, `fontenc`, `helvet`, `textcomp` | Codificación y tipografía |
| `geometry` | Márgenes y formato de página A4 |
| `amsmath`, `amssymb` | Notación matemática |
| `graphicx`, `adjustbox` | Inserción y escalado de figuras |
| `float`, `placeins` | Posicionamiento fijo de figuras/tablas (`[H]`, `\FloatBarrier`) |
| `tikz` (`shapes.multipart`, `shapes.geometric`, `arrows.meta`, `positioning`, `fit`, `backgrounds`) | Diagramas UML (clases, actividades, estados) |
| `xcolor`, `colortbl` | Color en tablas y encabezados |
| `array`, `tabularx`, `multirow`, `booktabs` | Tablas y esquemas de atributos |
| `enumitem` | Listas personalizadas |
| `microtype`, `parskip` | Tipografía y espaciado de párrafos |
| `titlesec` | Formato de secciones |
| `fancyhdr` | Encabezados y pies de página |
| `caption` | Formato de títulos de figuras/tablas |
| `hyperref` | Enlaces e hipervínculos en el PDF |
| `tcolorbox` (opción `most`) | Cajas de texto destacadas |

En **TeX Live** (Ubuntu/Debian) estos paquetes se instalan con:

```bash
sudo apt-get install texlive-full
```

o, para una instalación más ligera:

```bash
sudo apt-get install texlive-latex-extra texlive-pictures texlive-fonts-extra
```

En **MiKTeX** (Windows), las dependencias se resuelven automáticamente al compilar (instalación de paquetes on-the-fly).

## ▶️ Instrucciones de compilación

**Compilador:** `pdflatex`
**Archivo principal:** `EVALUACION_PRACTICA_U4_ALLAN_MENDOZA.tex`

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/AllanMendoza09/Evaluaci-n_Pr-ctica_Unidad_IV_Allan_Mendoza.git
   cd Evaluaci-n_Pr-ctica_Unidad_IV_Allan_Mendoza
   ```

2. Compilar el documento con `pdflatex` (se ejecuta dos veces para resolver referencias cruzadas, numeración de figuras/tablas e hipervínculos):
   ```bash
   pdflatex -interaction=nonstopmode EVALUACION_PRACTICA_U4_ALLAN_MENDOZA.tex
   pdflatex -interaction=nonstopmode EVALUACION_PRACTICA_U4_ALLAN_MENDOZA.tex
   ```

3. El PDF resultante se genera en la misma carpeta como:
   ```
   EVALUACION_PRACTICA_U4_ALLAN_MENDOZA.pdf
   ```

> No se requiere ejecutar `bibtex` en este documento, ya que no contiene una bibliografía asociada.

##Contenido del documento

| Actividad | Descripción |
|---|---|
| **P1** | Diagrama de clases UML (Paciente, Cita, Médico, Cupo) |
| **P2** | Diagrama de actividades UML del proceso "Agendar cita" (carriles Paciente / Sistema) |
| **P3** | Máquina de estados UML del ciclo de vida de la clase `Cita` |
| **P4** | Tabla de verificación cruzada entre P1, P2 y P3 |
| **P5** | Especificación de requisitos (2 RF + 2 RNF) con esquema de atributos según ISO/IEC/IEEE 29148:2018 |


