# Tema 1 — Desarrollo de Software (Resumen para examen tipo test)

---

## 1.1. Software del ordenador

### Hardware vs Software
- **Hardware**: parte física (teclado, ratón, monitor, discos duros, placa base...)
- **Software**: parte lógica que da instrucciones al hardware y almacena datos.

### Clasificación del software

**Según el tipo de trabajo:**
- **De sistema**: hace funcionar el hardware (sistemas operativos, controladores, herramientas de diagnóstico).
- **De aplicación**: programas para tareas específicas (ofimática, diseño asistido, software médico).
- **De programación/desarrollo**: herramientas para escribir programas (IDE, compiladores).

**Según el método de distribución:**
- **Shareware**: evaluación gratuita con limitaciones; requiere pago para versión completa (ej: Malwarebytes).
- **Freeware**: descarga y uso gratuito, pero conserva derechos de autor (ej: Firefox).
- **Adware**: incluye publicidad incrustada (ej: CCleaner).

### Licencias de software

**Software libre** (4 libertades):
1. Usar el programa con cualquier fin.
2. Saber cómo funciona y adaptarlo.
3. Compartir copias con otros usuarios.
4. Mejorar el programa y publicar las modificaciones.

> "Libre" ≠ gratis. Es libertad, no precio.

**Software propietario**: no permite acceder al código fuente, prohíbe redistribución, copia, reprogramación. Ej: Kaspersky, Microsoft Office.

**Licencia GPL** (General Public License): la más usada en software libre. Permite usar y cambiar el programa, con el requisito de hacer públicas las modificaciones.

---

## 1.2. Concepto de programa informático

Un programa informático es un fragmento de software formado por una secuencia de instrucciones escritas en lenguajes de programación (Java, C#, Python) que deben traducirse a lenguaje máquina.

### Arquitectura de Von Neumann
La CPU se basa en esta arquitectura. Componentes:

- **UC (Unidad de Control)**: interpreta y ejecuta instrucciones de la memoria principal, genera señales de control.
- **UAL/ALU (Unidad Aritmético-Lógica)**: ejecuta operaciones de cálculo, comparaciones y decisiones lógicas (siempre supervisada por la UC).
- **Registros**: almacenamiento interno temporal de la CPU.

**Arquitectura Harvard**: la memoria RAM y la memoria de instrucciones NO comparten características comunes. La CPU puede leer una instrucción y acceder a datos simultáneamente (a diferencia de Von Neumann, que usa el mismo bus).

### Registros de la UC

| Registro | Función |
|----------|---------|
| **CP** (Contador de Programa) | Dirección de la siguiente instrucción |
| **RI** (Registro de Instrucción) | Contiene el código de la instrucción (código de operación + dirección) |
| **RDM** (Registro de Dirección de Memoria) | Dirección de la posición de memoria a leer/escribir |
| **RIM** (Registro de Intercambio de Memoria) | Recibe/envía el dato de la posición apuntada por RDM |
| **DI** (Decodificador de Instrucción) | Extrae y analiza el código de la instrucción del RI |
| **Reloj** | Marca el ritmo con impulsos eléctricos constantes |
| **Secuenciador** | Órdenes sincronizadas con el reloj para ejecución ordenada |

### Fases de ejecución de una instrucción
1. **Fase de búsqueda**: localiza la instrucción en memoria principal → la envía a la UC.
2. **Fase de ejecución**: ejecuta las acciones de las instrucciones.

---

## 1.3. Código fuente, código objeto y código ejecutable. Máquinas virtuales

### Tipos de código

| Tipo | Descripción |
|------|-------------|
| **Código fuente** | Escrito por el programador en lenguaje de alto nivel. No ejecutable directamente. |
| **Código objeto** | Resultado de compilar el código fuente. Código intermedio de bajo nivel. No ejecutable aún. |
| **Código ejecutable** | Resultado de enlazar el código objeto con librerías. Ejecutable por la máquina. |

### Compilación
Proceso que convierte un programa a lenguaje máquina mediante:
- **Compilador**: traduce código fuente → código objeto. Si hay errores, no se genera.
- **Enlazador**: une código objeto con librerías → código ejecutable.

**Fases del compilador:**
1. **Análisis léxico**: lee el código y obtiene *tokens*. Ej: `resta = 2 - 1` → 5 tokens.
2. **Análisis sintáctico**: comprueba la estructura del programa y reglas sintácticas.
3. **Análisis semántico**: revisa declaraciones, tipos de expresiones, tamaño de arrays, etc.
4. **Generación de código intermedio**: representación intermedia para facilitar la traducción.
5. **Optimización de código**: mejora el código intermedio para mayor rapidez.
6. **Generación de código**: produce el código objeto.

### Máquinas virtuales
Software que ejecuta programas como si fuese una máquina real.

- **De sistema**: virtualizan máquinas con distintos SO (VMware, VirtualBox).
- **De proceso**: se ejecutan como un proceso normal. Solo soportan un proceso. Proporcionan entorno independiente del hardware y SO. Ej: **JVM (Máquina Virtual de Java)**.

### Flujo de Java (JVM):
1. Código fuente → archivo `.java`
2. Compilador `javac` → archivo `.class` (bytecode)
3. JVM traduce bytecode a código binario mediante **compilador JIT** (Just-In-Time)
4. Los `.class` se ejecutan en múltiples plataformas.

> **Desventaja de lenguajes con máquina virtual**: son más lentos que los lenguajes compilados, debido a la capa intermedia.

---

## 1.4. Tipos de lenguajes de programación

**Elementos de un lenguaje:**
- **Alfabeto/vocabulario**: símbolos permitidos.
- **Sintaxis**: reglas para construir con los símbolos.
- **Semántica**: reglas que determinan el significado.

### Según nivel de abstracción

| Nivel | Características | Ejemplos |
|-------|-----------------|----------|
| **Bajo nivel** | Lenguaje máquina (binario 0/1) y ensamblador. Específicos de cada procesador. | Ensamblador |
| **Nivel medio** | Características de bajo y alto nivel. Para sistemas operativos. | C |
| **Alto nivel** | Usa lenguaje natural (inglés). Necesita compilador. Independiente de la máquina. | C++, Java, Python, Pascal |

### Registros del ensamblador (x86)

| Registro 32 bits | Registro 16 bits | Registros 8 bits | Función |
|------------------|------------------|-------------------|---------|
| **EAX** | AX | AH, AL | Acumulador (multiplicación, división) |
| **EBX** | BX | BH, BL | Índice base (dirección de desplazamiento) |
| **ECX** | CX | CH, CL | Contador (propósito general) |
| **EDX** | DX | DH, DL | Datos (propósito general, divisor) |

> Ej: `ADD ECX, EBX` → suma contenido de EBX a ECX. `MOV AX, BX` → mueve contenido de BX a AX.

### Según forma de ejecución

| Tipo | Funcionamiento | Ejemplos |
|------|---------------|----------|
| **Compilados** | Traducen todo el código fuente a lenguaje máquina antes de ejecutar. Más rápidos. | C, C++, C#, Objective-C |
| **Interpretados** | Traducen y ejecutan instrucción por instrucción. Más lentos pero no requieren recompilar tras cambios. | PHP, JavaScript, Python, Perl, Ruby, ASP, Basic |

> **Java** usa ambos: compila a bytecode (compilación) y luego la JVM lo interpreta (interpretación).

### Según paradigma de programación

| Paradigma | Descripción | Ejemplos |
|-----------|-------------|----------|
| **Imperativos** | Secuencia de sentencias que manipulan información. Usan estructuras de control. La mayoría del software comercial. Incluye: estructurada, modular, OO. | Basic, Fortran, C, Ada, C++, Java, C# |
| **Funcionales** | Basados en funciones. No existe la operación de asignación. Resultado de un cálculo es entrada del siguiente. Apenas se usan en software comercial. | Lisp, Scheme, ML, Miranda, Haskell |
| **Lógicos** | Basados en razonamiento deductivo/inductivo. El programa es una base de datos de declaraciones lógicas. | Prolog |
| **Estructurados** | Usan 3 construcciones lógicas (secuencial, condicional, repetitiva). Programas creados por módulos independientes. | Pascal, C, Fortran, Modula-2 |
| **Orientados a objetos** | Definidos por objetos (atributos + métodos). Comunicación entre objetos por mensajes. Clase = plantilla para crear objetos. Reutilización de código. | C++, Java, Ada, Smalltalk, Ruby |

---

## 1.5. Fases del desarrollo de una aplicación

### Modelos de desarrollo

| Modelo | Descripción | Ventajas clave | Desventajas clave |
|--------|-------------|----------------|-------------------|
| **Cascada** | Etapas secuenciales: análisis → diseño → codificación → pruebas → mantenimiento. Para pasar a la siguiente hay que terminar la anterior. | Fácil de comprender y planificar. Alta calidad. Recursos mínimos. | Necesita todos los requisitos al inicio. Difícil volver atrás. Producto no disponible hasta el final. |
| **Cascada con realimentación** | Variante del cascada que permite volver a etapas anteriores si se detectan fallos. | Permite correcciones entre etapas. | Sigue siendo secuencial en esencia. |
| **Iterativo incremental** | Varios ciclos en cascada realimentados. Entrega software en **incrementos/prototipos** pequeños pero utilizables. | No necesita todos los requisitos al inicio. Entrega temprana. Feedback constante. | Difícil estimar coste final. Riesgo de no acabar. No recomendable para tiempo real o alta seguridad. |
| **Espiral** | Combina cascada con prototipos. Cada ciclo tiene 4 fases e incluye **análisis de riesgos**. | Análisis de riesgos en cada etapa. Reduce riesgos. | Difícil evaluar riesgos. Coste aumenta con iteraciones. |
| **Modelo en V** | Lado izquierdo: especificaciones. Lado derecho: pruebas. Similar al cascada pero con verificación emparejada. | Fácil localizar fallos. Cliente involucrado en pruebas. | Pruebas costosas. Requisitos pueden no estar bien definidos. |

### Fases del modelo en espiral (por ciclo):
1. **Determinar objetivos**: identificar objetivos, alternativas y restricciones.
2. **Análisis del riesgo**: evaluar alternativas, identificar riesgos, construir prototipos.
3. **Desarrollar y probar**: crear solución y verificar.
4. **Planificación**: revisar, decidir si continuar, planificar siguiente ciclo.

### Fase 1: Análisis
Especificar las características operativas del software, la interfaz y las restricciones.

**Técnicas de obtención de requisitos:**
- **Entrevistas**: conversación tradicional con el cliente.
- **JAD** (Join Application Design): dinámica de grupo (talleres) con todos los roles.
- **JRP** (Joint Requirements Planning): similar a JAD pero con la dirección de alto nivel.
- **Brainstorming**: tormenta de ideas, ideal para inicio del proyecto.
- **Prototipos**: versión inicial del sistema para evaluar soluciones.
- **Casos de uso**: definen actores (fuera del sistema) y lo que debe hacer el sistema.

**Tipos de requisitos:**
- **Funcionales**: describen qué hace el sistema, reacciones ante entradas.
- **No funcionales**: limitaciones sobre la funcionalidad (fiabilidad, almacenamiento, restricciones).

**Modelos de representación:**
- **Basado en escenario**: casos de uso, historias de usuario.
- **Modelo de datos**: diccionario de datos (DD), diagrama entidad/relación (DER).
- **Orientado al flujo**: DFD (diagrama de flujo de datos), DFC (diagrama de flujo de control), DTE (diagrama de transición de estados).

> El documento final de esta fase es el **ERS** (Especificación de Requisitos de Software).

### Fase 2: Diseño

**Tipos de diseño:**
- **Diseño estructurado**: basado en flujo de datos. Construcciones:
  - **Secuencial**: ejecución sentencia por sentencia.
  - **Condicional**: if-then-else. Selección múltiple.
  - **Repetitiva**: hacer-hasta (do-while, se ejecuta al menos 1 vez) y mientras (while, comprueba primero).

**Divisiones del diseño estructurado:**
1. **Diseño de datos**: transforma información del análisis en estructuras de datos.
2. **Diseño arquitectónico**: estructura de componentes, propiedades e interacciones (como el plano de una casa).
3. **Diseño de la interfaz**: comunicación software-usuario y con otros sistemas (UI, interfaces externas).
4. **Diseño a nivel de componentes (procedimental)**: descripción detallada de cada componente (como planos de cada habitación).

**Notaciones gráficas para diseño procedimental:**

| Herramienta | Elementos |
|-------------|-----------|
| **Diagramas de flujo** | Caja = paso del proceso, Rombo = condición lógica, Flechas = flujo de control |
| **Diagrama de cajas** | Secuencia: cajas seguidas; Condicional: caja SI + caja NO; Repetitiva: caja dentro de caja con condición; Selección múltiple: columnas por caso |
| **Tablas de decisión** | Condiciones (filas superiores) + Acciones (filas inferiores) + Reglas (columnas). Pasos: 1) listar condiciones y acciones, 2) relacionar conjuntos con acciones, 3) determinar reglas |
| **Pseudocódigo** | Texto descriptivo mezclando lenguaje natural con sintaxis de programación. No es un lenguaje, no compila. No tiene estándar definido. |

**Diseño orientado a objetos (DOO):** usa UML. 5 clases de diseño:
1. **Clases de interfaces**: interacción usuario-máquina.
2. **Clases de dominio de negocio**: elementos del dominio.
3. **Clases de proceso**: implementación a bajo nivel.
4. **Clases de persistencia**: almacenamiento de datos (BD).
5. **Clases de sistema**: comunicación con el exterior.

### Fase 3: Codificación
Transformar el diseño en código fuente mediante lenguajes de programación.

**Normas de codificación en Java:**
- Archivos: código fuente `.java`, compilados `.class`.
- Organización: cada archivo = 1 clase pública + posibles clases privadas e interfaces.
- Orden del archivo: 1) Comentarios (nombre, versión, fecha, copyright), 2) `package` e `import`, 3) Declaración clase/interfaz, 4) Variables estáticas (públicas → protegidas → privadas), 5) Variables de instancia, 6) Constructores, 7) Métodos.
- **Indentación**: 4 espacios. Líneas de código ≤ 80 caracteres. Líneas de comentarios ≤ 70.
- **Comentarios**: de documentación (`/**...*/`, procesables por Javadoc) y de implementación (bloque `/* */`, línea `/* */`, corto `//`).
- **Nombres**: paquetes en minúscula; clases/interfaces con primera letra mayúscula; métodos con verbo en minúscula + mayúscula; variables cortas y significativas; constantes en MAYÚSCULA con subrayados.
- Resultado: código fuente → compilador → código objeto → enlazador + librerías → código ejecutable.

### Fase 4: Pruebas
Buscar errores en codificación, especificación o diseño.

**Tareas:**
- **Verificación**: comprobar que el software cumple los requerimientos.
- **Validación**: encontrar situaciones donde el software es incorrecto.

**Recomendaciones:**
- Cada prueba debe definir resultados de salida esperados.
- Evitar que el programador pruebe sus propios programas.
- Comprobar cada resultado en profundidad.
- Incluir datos válidos e inválidos.
- Comprobar que el software hace lo que debe y **lo que NO debe hacer**.
- No hacer pruebas no documentadas.
- Una prueba tiene éxito si encuentra un error no detectado antes.

**Flujo de pruebas:**
1. Planificación → 2. Diseño → 3. Ejecución → 4. Evaluación → 5. Depuración → 6. Análisis de errores

**Técnicas:**
- **Caja negra**: valida requisitos funcionales sin mirar el código interno.
- **Caja blanca**: valida la estructura interna del sistema.

### Fase 5: Documentación

**Tipos:**
1. **Documentación del proceso**: registra el proceso de desarrollo (planes, estimaciones, horarios).
2. **Documentación del producto**: describe el producto (documentación del sistema + documentación del usuario).

**Documentación del usuario:**
- **Orientada a usuarios finales**: describe funcionalidad para interactuar con el sistema.
- **Orientada a administradores**: gestión de programas y resolución de problemas.

**Tipos de manuales de usuario:**
| Manual | Destinatario | Contenido |
|--------|-------------|-----------|
| Manual introductorio | Usuarios noveles | Cómo empezar, solución de errores |
| Manual de referencia | Usuarios experimentados | Descripción detallada, lista de errores |
| Guía del administrador | Administradores | Tareas, mensajes, respuestas del operador |

**Documentación del sistema** (debe incluir como mínimo: especificación, diseño arquitectónico, código fuente).

**IEEE std 1063-2001**: componentes obligatorios del documento de usuario (identificación, tabla de contenidos, introducción, procedimientos, comandos, errores, glosario, índice, etc.).

### Fase 6: Explotación
Instalación y puesta en marcha. Tareas: gestión de backups, carga/descarga de datos, monitorización, soporte al usuario, estrategia de implementación.

### Fase 7: Mantenimiento
Modificación del producto después de la entrega.

**Tipos de mantenimiento:**
1. **Recuperación de fallos**: corregir errores. Los errores de codificación son los menos costosos, los de diseño los más caros.
2. **Adaptación ambiental**: adaptar a cambios de hardware, SO, etc.
3. **Incremento de funcionalidad**: nuevos requisitos por cambios empresariales.

**Factores que encarecen el mantenimiento:**
- Estabilidad del equipo (el equipo original se disuelve).
- Diferencia de contratos (desarrollo y mantenimiento separados).
- Habilidades del equipo de mantenimiento (más inexperto).
- Antigüedad del programa (la estructura se degrada con los cambios).

---

## 1.6. Metodologías ágiles

Métodos de gestión basados en **flexibilidad**, **inmediatez** y **trabajo colaborativo**.

**Ventajas:** ahorro de tiempo y costes, satisfacción del cliente, motivación del equipo, calidad, alerta rápida de errores.

**Dificultades:** el cliente tiene otras presiones, el equipo no siempre está cohesionado, cambios difíciles con muchos participantes, plazos ajustados.

### SCRUM
- Trabajo **iterativo** con **sprints** (2-4 semanas).
- 3 fases: planificación → ciclos (sprints) → documentación.
- **Reunión diaria** (máx. 15 min): ¿qué hice ayer?, ¿qué haré hoy?, ¿qué problemas tengo?
- **Revisión del sprint**: al final, analizar qué se completó.
- **Retrospectiva del sprint**: al final, impresiones para mejora del proceso.
- Basado en el conocimiento de equipos **autoorganizados**.

### XP (Programación Extrema)
- Potencia las **relaciones interpersonales** y el trabajo en equipo.
- Requisitos como **historias de usuario**.
- **Programación a pares** (trabajo en pareja).
- **Refactorización** constante.
- Valora: individuos sobre procesos, software funcionando sobre documentación, colaboración con el cliente, respuesta al cambio.
- Ideal para proyectos con requisitos imprecisos y cambiantes.

### Kanban
- Palabra japonesa: "tarjetas visuales".
- Creado en Toyota. Aplicado a proyectos software.
- Visualiza el trabajo en bloques con barras de progreso.
- Limita el **WIP** (Work In Progress): cuántas tareas en cada estado.

### RUP (Rational Unified Process)
- Dirigido por **casos de uso**.
- Centrado en la **arquitectura** del software.
- **Iterativo e incremental**: pequeños proyectos que incrementan funcionalidad.
- 3 perspectivas:
  1. **Dinámica**: fases sobre el tiempo.
  2. **Estática**: actividades del proceso.
  3. **Práctica**: buenas prácticas (gestión requisitos, modelado UML, verificación calidad).

---

## 1.7. Proceso de obtención de código ejecutable (Herramientas)

| Herramienta | Función |
|-------------|---------|
| **Editor** | Crear código fuente. Puede marcar sintaxis y autocompletar. Ej: IntelliJ IDEA, Notepad++, Sublime Text. |
| **Compilador** | Traduce código fuente a lenguaje máquina. |
| **Enlazador** | Une código objeto con librerías, elimina recursos innecesarios → archivo ejecutable. |
| **Librerías** | Archivos con funcionalidades reutilizables. En Windows: DLL (.dll, .exe). |

---

## Preguntas frecuentes de test (repaso rápido)

1. **¿Qué tipo de lenguaje es Python?** → Alto nivel.
2. **¿Qué función realiza la ALU?** → Operaciones aritméticas, decisiones lógicas Y comparaciones (TODAS).
3. **¿El registro EAX tiene capacidad de?** → 32 bits.
4. **¿Cuál NO es de alto nivel?** → Ensamblador.
5. **¿Qué es el pseudocódigo?** → Representación de algoritmos (no compila, no es estándar).
6. **¿Desventaja del modelo en espiral?** → Es difícil evaluar los riesgos.
7. **¿En los DFD, los procesos se representan como?** → Burbujas ovaladas o circulares.
8. **¿Prueba con entrada 4 y salida 24 en un factorial?** → Prueba de caja negra.
9. **¿En fase de análisis se hacen diagramas de clases?** → Falso (se hacen en diseño).
10. **¿En fase de análisis se capturan requisitos no funcionales?** → Verdadero.
11. **¿Cómo empieza un archivo Java?** → Comentarios con nombre, versión, fecha y copyright (NO package primero).
12. **¿Líneas de código > 80 caracteres recomendable?** → Falso (≤ 80).
13. **¿SCRUM trabaja por sprints?** → Verdadero.
14. **¿Qué caracteriza a XP?** → Colaboración, valoración del programador, respuesta rápida a cambios (TODAS).
15. **¿Software libre puede ser vendido?** → Verdadero.
16. **¿Adware, shareware o freeware?** — Freeware es gratuito con derechos de autor. Shareware con limitaciones hasta pago. Adware con publicidad.
17. **¿Herramientas CASE?** → Automatizan actividades del ciclo de vida del software.
18. **¿Upper CASE vs Low CASE?** → Upper: análisis/diseño. Low: implementación/pruebas/mantenimiento.
