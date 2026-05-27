# Contexto — Resúmenes Entornos de Desarrollo

## Origen
- **PDF**: `DAX_M05_2503_D_QA03.pdf` (ILERNA, 3.ª edición, marzo 2025, 189 páginas)
- **Extracción**: `pdfplumber` (Python)
- **Texto completo**: `C:\Users\andre\AppData\Local\Temp\opencode\dax_texto.txt`

## Resúmenes generados

| Archivo | Tema | RAs cubiertos | Preguntas test |
|---------|------|---------------|----------------|
| `Tema 1 Entornos.md` | Desarrollo de software | RA1 | 17 |
| `Tema 2 Entornos.md` | Instalación y uso de entornos | RA2 | 20 |
| `Tema 3 Entornos.md` | Diseño y realización de pruebas | RA3 | 31 |
| `Tema 4 Entornos.md` | Documentación y optimización | RA4 | 36 |
| `Tema 5 Entornos.md` | Diagramas de clases (UML) | RA5 | 23 |
| `Tema 6 Entornos.md` | Diagramas de comportamiento (UML) | RA6 | 25 |

**Total preguntas test**: 152

## Mapeo libro PDF → Resúmenes

| PDF | Contenido | Resumen | Entra en examen |
|-----|-----------|---------|-----------------|
| Tema 1 | Desarrollo de software | Tema 1 | ✅ |
| Tema 2 | Instalación y uso de entornos | Tema 2 | ✅ |
| Tema 3 | Diseño y realización de pruebas | Tema 3 | ✅ |
| Tema 4 | Documentación y optimización | Tema 4 | ✅ |
| Tema 5 | Introducción al UML | Tema 5 (intro) | ✅ Parcial |
| Tema 6 | Ingeniería inversa de software | Disperso en Tema 5 | ✅ Parcial |
| Tema 7 | Elaboración de diagramas de clases | Tema 5 (principal) | ✅ |
| Tema 8 | Elaboración de diagramas de comportamiento | Tema 6 | ✅ |

## Cobertura por Resultado de Aprendizaje

### RA1 — Desarrollo de software ✅ Completo
- Programa informático y representación (código fuente, objeto, ejecutable)
- Tipos de lenguajes y paradigmas
- Fases del ciclo de vida
- Generación de ejecutable y herramientas
- Metodologías ágiles (SCRUM, XP, Kanban, RUP)

### RA2 — Entornos de desarrollo (IDEs) ✅ Completo
- Funciones de un IDE (editor, compilador, intérprete, debugger, GUI, control de versiones)
- Instalación y configuración (Eclipse)
- Editar, compilar y ejecutar
- Herramientas automatizadas (CASE: Upper/Lower)

### RA3 — Diseño y realización de pruebas ✅ Completo
- Planificación de pruebas (precondiciones, postcondiciones, aserciones)
- Tipos: funcionales, estructurales, regresión, unidad, integración, validación, sistema
- Diseño de casos de prueba: valores límite, clases de equivalencia, camino básico
- Automatización (JUnit: métodos, anotaciones, pruebas parametrizadas)
- **Documentación de incidencias y dobles de prueba (mocks, stubs, fakes, dummies, spies)** — Añadido extra

### RA4 — Optimización, refactorización y control de versiones ✅ Completo
- Refactorización y bad smells
- Patrones de diseño (estructurales, comportamiento, creacionales)
- Relación con pruebas (regresión)
- Analizadores de código (linters)
- Control de versiones: repositorios, trunk, branch, tag, checkout, commit, merge
- GIT y SVN en Eclipse
- **Integración continua (CI)** — Añadido extra

### RA5 — Diagramas de clases (UML) ✅ Completo
- Clases: atributos, métodos y visibilidad (+, -, #, ~)
- Objetos y principios OO (abstracción, encapsulación, modularidad, herencia, polimorfismo)
- Tipos de relaciones: asociación, composición, agregación, herencia, dependencia
- Notación formal UML
- Ingeniería inversa y generación automática de código (Papyrus)

### RA6 — Diagramas de comportamiento (UML) ✅ Completo
- Tipos: casos de uso, actividad, estado, secuencia, comunicación
- Casos de uso: actores, escenarios, `<<include>>`, `<<extend>>`, generalización
- Diagrama de secuencia: línea de vida, síncrono/asíncrono, `opt`/`alt`/`loop`
- Diagrama de comunicación: objetos, numeración, iteración
- Diagrama de estados: eventos, transiciones
- Diagrama de actividades: flujo de control, bifurcaciones, calles

## Decisiones tomadas
- Los temas 5 y 6 del PDF **no entran como tal** en el examen, pero se extrajo lo relevante (intro UML, ingeniería inversa para generación de código)
- Se añadió contenido extra no presente en el PDF pero sí en los RAs: mocks/stubs (Tema 3) e integración continua (Tema 4)
- El archivo `tema 1.md` (en minúscula) es una copia duplicada; usar `Tema 1 Entornos.md`
