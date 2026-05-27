# Tema 2 — Instalación y uso de entornos de desarrollo (Resumen para examen tipo test)

---

## 2.1. Funciones de un entorno de desarrollo

Un **IDE** (Entorno Integrado de Desarrollo) es una aplicación formada por un conjunto de herramientas de programación que simplifican y agilizan el desarrollo. Puede usarse con uno o varios lenguajes.

### Componentes de un IDE

| Componente | Función |
|------------|---------|
| **Editor de texto** | Escribir el código fuente |
| **Compilador** | Traducir código fuente (alto nivel) a lenguaje de bajo nivel que la máquina interpreta |
| **Intérprete** | Traduce instrucción por instrucción durante la ejecución. Más lento que el compilador, pero no depende de la máquina, sino del propio intérprete |
| **Depurador (debugger)** | Depura y limpia errores. Permite detener el programa en **puntos de ruptura** para examinar la ejecución |
| **Constructor de interfaz gráfica** | Simplifica la creación de GUI mediante editor **WYSIWYG** (What You See Is What You Get) de arrastrar y soltar. En Java: **Swing** |
| **Control de versiones** | Controla cambios en las aplicaciones, obteniendo revisiones y versiones. Ej: **GIT**, **TFS** |

---

## 2.2. Instalación de un entorno de desarrollo (Eclipse)

### 2.2.1. Instalación de Eclipse

**Requisitos:**
- SO: Windows, Linux o Mac.
- Tener instalado el **JDK** (Java Development Kit) de Oracle (recomendado JDK 7 o superior).

**Pasos de instalación:**
1. Descargar de la web oficial: **eclipse.org**
2. Descomprimir el fichero en un directorio
3. Ejecutar `eclipse.exe`
4. Configurar el **workspace** (espacio de trabajo): aquí se guardan las preferencias de configuración y los proyectos
5. Por defecto se abre la **perspectiva de Java**
6. Se pueden instalar **plugins** para trabajar con otros lenguajes (como XML)
7. Crear proyecto: **Archivo → New → Java Project**
8. Especificar la versión de JDK instalada
9. Ir a la carpeta `src` → **New → Class**
10. Introducir nombre del paquete, clase y método `public static void Main()`

### 2.2.2. Actualización de Eclipse

1. **Window → Preferences → Install/Update → Available Software Sites**
2. Clic en **Add** e introducir URL del nuevo repositorio (ej: `https://download.eclipse.org/releases/2020-03/`)
3. **Reiniciar** el IDE para que los cambios sean efectivos

### 2.2.3. Uso básico — Proyecto con interfaz gráfica (Swing)

**Instalación del plugin de Swing:**
1. **Help → Install New Software**
2. Botón **Add** → URL del plugin
3. Seleccionar todos los paquetes de diseño de Swing
4. Reiniciar
5. **New → Other → WindowBuilder/Swing Designer → Application Window**

**Vista de diseño (4 bloques):**

| Bloque | Función |
|--------|---------|
| **Structure** | Vista jerárquica de los componentes agregados a la ventana |
| **Properties** | Propiedades del elemento seleccionado |
| **Palette** | Elementos contenedores que se pueden añadir a la ventana |
| **Ventana/Formulario** | Espacio donde se añaden los elementos |

- Para posicionar libremente: arrastrar **Absolute layout** (Palette → Layouts) al marco interno.
- Modos de edición: **Source** (código fuente) o **Design** (diseño).
- Alternativa: clic derecho → **Open With → WindowBuilder Editor**.

### 2.2.4. Entornos de desarrollo libres y comerciales

| IDE | Características | Lenguajes |
|-----|----------------|-----------|
| **Eclipse** | Código abierto, multiplataforma. GUI con **Swing**. Ampliable con plugins. | Java, C++, PHP, Perl, etc. |
| **Visual Studio** | Microsoft, versión de pago. Gratuito: **Visual Studio Community**. GUI multiplataforma con **WPF + XAML**. | Lenguajes Microsoft |
| **IntelliJ IDEA** (JetBrains) | Versión **Community** gratuita. | Kotlin, Android, Java, Groovy |
| **NetBeans** | Libre, multilenguaje, multiplataforma. Originalmente para Java. Ampliable con plugins. | Java, Android, JavaScript, C/C++ |
| **CodeLite** | Código abierto (GNU). Usa wxWidgets para su interfaz. Filosofía de herramientas libres. | PHP, Node.js |

### 2.2.5. Herramientas CASE

Conjunto de aplicaciones que **automatizan las actividades del ciclo de vida del software**.

**Por etapas del ciclo de vida:**

| Tipo | Etapas | Ejemplo |
|------|--------|---------|
| **Upper CASE** | Captura de requisitos, análisis y diseño | Herramientas para modelar diagramas UML |
| **Low CASE** | Implementación, pruebas y mantenimiento | Bugzilla (detección de errores) |

**Por funcionalidad:**

| Herramienta | Función | Ejemplo |
|-------------|---------|---------|
| **De diagramas** | Representar componentes del sistema y su interacción | Flow Chart Maker |
| **De documentación** | Documentar todo el proceso de ingeniería (manuales de usuario, instalación, sistema...) | Doxygen |
| **De análisis** | Analizar automáticamente errores o inconsistencias en diagramas | CaseComplete |
| **De control de cambios** | Destacar cambios, gestionarlos, gestionar archivos | GitHub |
| **De mantenimiento** | Gestionar la fase de mantenimiento, reportar errores, analizar causas | Bugzilla |

> Las herramientas CASE proporcionan: generación semiautomática de código, refactorización y editores de UML (todas correctas).

---

## Preguntas frecuentes de test (repaso rápido)

1. **¿Qué es un IDE?** → Aplicación con herramientas de programación que simplifican y agilizan el desarrollo.
2. **¿El intérprete es más rápido que el compilador?** → Falso (es más lento, pero no depende de la máquina).
3. **¿Qué significa WYSIWYG?** → "What You See Is What You Get" (lo que ves es lo que obtienes).
4. **¿Qué herramienta GUI se usa en Java con Eclipse?** → Swing.
5. **¿Ejemplos de control de versiones?** → GIT, TFS.
6. **¿Qué es el workspace en Eclipse?** → Espacio de trabajo donde se guardan preferencias y proyectos.
7. **¿Requisito para instalar Eclipse?** → JDK 7 o superior.
8. **¿Cómo se actualiza Eclipse?** → Window → Preferences → Install/Update → Available Software Sites → Add URL → Reiniciar.
9. **¿Para qué sirve Absolute layout en Swing?** → Permite colocar componentes en cualquier parte de la ventana.
10. **¿Qué IDE es de Microsoft?** → Visual Studio.
11. **¿Qué IDE es de JetBrains?** → IntelliJ IDEA.
12. **¿Qué diferencia hay entre Upper CASE y Low CASE?** → Upper: análisis y diseño. Low: implementación, pruebas y mantenimiento.
13. **¿Ejemplo de herramienta CASE de documentación?** → Doxygen.
14. **¿Ejemplo de herramienta CASE de control de cambios?** → GitHub.
15. **¿Ejemplo de herramienta CASE de mantenimiento?** → Bugzilla.
16. **¿Eclipse permite modelar en UML?** → Verdadero (mediante plugins).
17. **¿NetBeans es de código abierto?** → Sí, libre y multilenguaje.
18. **¿CodeLite usa qué para su interfaz?** → wxWidgets.
19. **¿Qué depurador permite detener el programa en puntos de ruptura?** → Debugger.
20. **¿Qué es un plugin?** → Extensión que añade funcionalidades al IDE (ej: trabajar con XML en Eclipse).
