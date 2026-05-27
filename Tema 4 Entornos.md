# Tema 4 — Documentación y optimización (Resumen para examen tipo test)

---

## 4.1. Refactorización

**Concepto**: optimizar un código previamente escrito realizando cambios en la estructura interna **sin alterar el comportamiento final ni los resultados**. Objetivo: limpiar el código para que se entienda mejor y se modifique más fácilmente.

> **Refactorizar ≠ Optimizar**: Ambos modifican el código sin cambiar su funcionalidad, pero optimizar suele introducir dificultad al código.

**Aspectos importantes:**
- Se reestructura el código sin cambios significativos en él.
- Los IDE (como Eclipse) soportan la refactorización. El IDE conoce las relaciones entre métodos y clases para hacer cambios.
- **Antes de refactorizar hay que definir correctamente los casos de prueba.**

### 4.1.1. Cuándo refactorizar — Bad Smells

La refactorización se hace a medida que se desarrolla. Martin Fowler y otros diagnosticaron los **bad smells** (malos olores): indicios de que el sistema no funciona como debe.

| Bad Smell | Descripción | Solución |
|-----------|-------------|----------|
| **Código duplicado** (duplicated code) | **Principal razón** para refactorizar. Código repetido. | Unificar el código |
| **Métodos muy largos** (long method) | Pueden estar compuestos de métodos más pequeños. | Dividirlos para que puedan reutilizarse |
| **Clases muy grandes** (large class) | Muchas responsabilidades, demasiados métodos y atributos. | Crear clases más pequeñas y delimitadas |
| **Lista de parámetros extensa** (long parameter list) | Las funciones deben tener el mínimo de parámetros. Problema de encapsulación. | Crear una clase objeto con esos datos |
| **Cambio divergente** (divergent change) | Una clase se modifica por diferentes motivos no relacionados. | Eliminar o dividir la clase |
| **Cirugía a tiro de pistola** (shotgun surgery) | Cambios adicionales necesarios tras modificar una clase para compatibilizar. | — |
| **Envidia de funcionalidad** (feature envy) | Un método usa más elementos de **otra** clase que de la suya propia. | Pasar el método a la clase que más usa |
| **Clase de solo datos** (data class) | Clase que solo tiene atributos y métodos de acceso (getters/setters). No debería ser lo habitual. | — |
| **Legado rechazado** (refused bequest) | Subclases que usan características de superclase, pudiendo indicar error en la jerarquía. | — |

**Zonas conflictivas para refactorizar:** bases de datos e interfaces.

### 4.1.2. Refactorización en Eclipse

Clic derecho sobre el elemento → **Refactor** → elegir método.

| Método de refactorización | Función |
|---------------------------|---------|
| **Rename** | Cambia el nombre de cualquier identificador Java. Se modifican todas las referencias automáticamente. |
| **Move** | Mueve la clase de un paquete a otro. Cambia el archivo .java y todas las referencias. |
| **Extract Interface** | Escoge métodos de una clase para crear una **interface**. La interfaz define métodos pero no los desarrolla. |
| **Extract Superclass** | Extrae una **superclase**. Se pueden seleccionar métodos y atributos para la nueva superclase. |
| **Pull Up** | Pasa un método de una **subclase** (clase hija) a una **superclase**. |
| **Pull Down** | Pasa un método de una **superclase** a una **subclase** (clase hija). |
| **Extract Constant** | Convierte un número o cadena en una **constante**. Modifica el valor del literal en un único lugar. |
| **Extract Local Variable** | Asigna una expresión a una variable local. La misma expresión en otro método no se modifica. |
| **Convert Local Variable to Field** | Convierte una variable local en un **atributo privado** de la clase. |
| **Extract Method** | Convierte un bloque de código en un **método**. Muy útil para métodos muy largos o código repetido. **No debe llevar llaves abiertas.** |
| **Change Method Signature** | Cambia la **firma** de un método: nombre y parámetros. |
| **Inline** | Ajusta una referencia a una variable o método con la línea donde se usa → una única línea de código. |
| **Member Type to Top Level** | Convierte una clase anidada en una clase de nivel superior con su propio archivo Java. |
| **Convert Anonymous Class to Nested** | Convierte una clase anónima a una clase anidada. Clase anónima: usa `new` seguido de definición entre llaves, o `new` + nombre de clase/interfaz. |

### 4.1.3. Refactorización y pruebas

**Requisitos de los casos de prueba para refactorizar:**
- Recomendable que sean **automáticos**.
- Reportar los casos de fallo y errores.
- Deben poder ejecutarse de forma **independiente**.

**Proceso:** 1) Ejecutar pruebas antes → 2) Analizar cambios → 3) Aplicar cambios → 4) Ejecutar pruebas después (deben dar los mismos resultados).

**Importancia de las pruebas unitarias para refactorizar:**
- Previenen de las **pruebas de regresión** (volver a probar tras cambios).
- Facilitan refactorizar al dar **seguridad** para eliminar riesgos de errores.
- Mejoran el diseño de la implementación (si el código es complejo de probar → hay que refactorizar).

**Ventajas de refactorizar:**
- Facilita la comprensión del código para nuevos programadores.
- Favorece la detección de errores (código más comprensible → más robusto).
- Mayor rapidez en la programación.
- Al reducir la complejidad, la calidad se incrementa.

**Desventajas / zonas conflictivas:**
- Interfaces: si no se tiene acceso al código fuente, la refactorización es problemática.
- Bases de datos: el aplicativo está fuertemente cohesionado con la BD. Una migración de BD implica cambios estructurales y de datos.

### 4.1.4. Patrones de diseño

Un **patrón de diseño** es una solución replicable en distintos desarrollos de software. Describe cómo afrontar un problema en diferentes situaciones.

**Estructura de un patrón:**
1. **Nombre**: descripción resumida del problema y posibles soluciones.
2. **El problema**: descripción detallada (requisitos, restricciones, propiedades de la solución).
3. **La solución**: plantilla para rellenar en situaciones concretas (solución abstracta y general, no una implementación concreta).
4. **Consecuencias**: ventajas e inconvenientes.

**Tipos de patrones:**

| Tipo | Descripción | Ejemplo |
|------|-------------|---------|
| **Estructurales** | Cómo se relacionan unos objetos con otros. | **Adapter**: comunica dos clases con interfaces diferentes mediante un objeto intermedio. |
| **De comportamiento** | Responsabilidades entre los objetos. | **Iterator**: moverse por elementos de forma secuencial sin entrar en su implementación. |
| **Creacionales** | Ayudan a la creación de nuevos objetos sin entrar en la implementación del resto. | **Singleton**: delimita a una el número de instancias de una clase y concede acceso global. |

---

## 4.2. Control de versiones

Capacidad de **recordar todos los cambios** realizados en la estructura de directorios y en el contenido de los archivos. Permite recuperar carpetas, archivos o proyectos en un momento dado. Es necesario saber **qué cambios, quién los hace y cuándo**.

### Terminología

| Término | Definición |
|---------|-----------|
| **Repositorio** | Lugar donde se almacenan los datos y los cambios realizados. Actúa como servidor de archivos. |
| **Revisión / Versión** | Versión concreta de los datos. La última se identifica como **HEAD** (cabeza). |
| **Etiqueta (tag)** | Se crea para localizar/recuperar en cualquier momento una versión concreta del desarrollo. |
| **Tronco (trunk)** | **Línea principal** del desarrollo del proyecto. |
| **Rama (branch)** | Copias de carpetas, archivos o proyectos para nuevas funcionalidades o corrección de errores. |
| **Checkout (desplegar)** | Copia del proyecto del repositorio al equipo local. |
| **Commit / Check-in (confirmar)** | Confirmar los cambios locales para integrarlos al repositorio. |
| **Export (exportación)** | Similar al checkout, pero **no se vincula** la copia con el repositorio. |
| **Import (importación)** | Subida de carpetas y archivos al repositorio. |
| **Update (actualizar)** | Integrar los cambios del repositorio en la copia de trabajo local. |
| **Merge / Fusión** | Unir cambios de uno o varios archivos en una única revisión. Se usa cuando hay varias ramas. |
| **Conflicto** | Ocurre cuando dos usuarios modifican el mismo archivo. Se debe resolver manualmente. |
| **Resolver conflicto** | Actuación del usuario para atender varios conflictos. |

### Flujo de trabajo con control de versiones
1. Crear una copia local con **checkout**.
2. Realizar las modificaciones.
3. Subir las modificaciones con **commit**.
4. Si la copia ya está vinculada: hacer **update** para trabajar sobre la última versión.

### 4.2.1. Repositorio (estructura)

El proyecto se ve como un **árbol**:

| Elemento | Función |
|----------|---------|
| **Trunk (tronco)** | Guarda las carpetas del proyecto. Línea principal, versión básica. |
| **Tags (etiquetas)** | Copia del proyecto/archivo que **no se modifica**. Útiles para versiones finalizadas. |
| **Branches (ramas)** | Desarrolla versiones que serán publicadas. Copia del tronco modificada para obtener un producto final distinto al original. Modificaciones de versiones cerradas. |

### 4.2.2. Tipos de herramientas

**GIT** (https://git-scm.com/):
- Código libre, para pequeños y grandes proyectos.
- **Característica distintiva**: modelo de ramificación.
- Permite:
  - Cambios de contexto sin conflictos (crear rama para probar, volver atrás, parchear).
  - Líneas de código basadas en roles (una rama para producción, otra para pruebas).
  - División del trabajo basada en funciones (cada programador en su funcionalidad → fusionar al terminar).

**Subversion (SVN) en Eclipse:**
- Instalar plugin **Subversive SVN** desde Eclipse Marketplace (Help → buscar Subclipse → instalar).
- **Show View → Other → SVN → SVN Repositories**.
- Añadir repositorio con la URL del servidor.
- **Añadir proyecto**: clic derecho → **Team → Share Project** → seleccionar SVN → elegir repositorio y carpeta trunk.
- **Operaciones SVN**: Check Out (copia en carpeta actual), Check Out As (copia en carpeta elegida), Show History (historial de revisiones).
- Símbolo `>` en elementos indica cambios realizados.
- **Synchronize** (barra de botones o Team Synchronizing): ver cambios, hacer update, validar o ver conflictos.
  - Flecha negra hacia fuera = cambios salientes.
  - Signo `+` = archivo nuevo.
- **Solución de conflictos**: dos usuarios modifican el mismo archivo y mismas líneas. Para resolver: hacer **Mark as Merged**. Si no se hace, Subversive sigue creyendo que hay conflicto y no dejará validar.

---

### 4.2.3. Integración continua (CI)

La **integración continua** (Continuous Integration, CI) es una práctica de desarrollo de software donde los miembros del equipo integran su trabajo **frecuentemente** (al menos una vez al día). Cada integración se verifica mediante una **compilación automática** y **pruebas automatizadas** para detectar errores lo antes posible.

**Principios de la integración continua:**
- Los desarrolladores suben cambios al repositorio compartido varias veces al día.
- Cada commit dispara una build automática.
- Si la build o las pruebas fallan, el equipo es notificado inmediatamente.
- El objetivo es detectar y corregir errores de integración **lo antes posible**, reduciendo el coste de reparación.

**Flujo de trabajo típico de CI:**

```
Desarrollador → Commit → Repositorio → Servidor CI → Build + Pruebas → Notificación
                                                         ↓
                                                ¿Éxito? → Sí → Despliegue
                                                         ↓
                                                         No → Notificar error
```

**Beneficios de la CI:**
- Detección temprana de errores de integración.
- Reducción del tiempo de corrección de bugs.
- Mayor calidad del software (pruebas constantes).
- Disponibilidad de una versión estable y actualizada del producto.
- Eliminación del "funciona en mi máquina" (entorno estandarizado).
- Mayor confianza para realizar cambios y refactorizaciones.

**Herramientas de CI más comunes:**

| Herramienta | Descripción |
|-------------|-------------|
| **Jenkins** | La más popular. Open source. Altamente configurable con plugins. |
| **GitHub Actions** | Integrada en GitHub. Ejecuta workflows definidos en YAML. |
| **GitLab CI/CD** | Integrada en GitLab. Pipeline definido en `.gitlab-ci.yml`. |
| **CircleCI** | CI basado en la nube. Rápido y flexible. |
| **Travis CI** | Pionero en CI en la nube. Integrado con GitHub. |
| **Azure DevOps** | Suite completa de Microsoft para CI/CD. |
| **Bamboo** | De Atlassian (misma empresa que JIRA). |

**Conceptos relacionados:**

| Término | Descripción |
|---------|-------------|
| **Build (compilación)** | Proceso de convertir código fuente en un artefacto ejecutable (compilar, empaquetar). |
| **Pipeline** | Secuencia de etapas automatizadas (build → test → deploy). |
| **CD (Continuous Delivery/Deployment)** | Entrega continua: cambios listos para producción en cualquier momento. Despliegue continuo: cambios se despliegan automáticamente. |
| **Artefacto** | Resultado de la build (JAR, WAR, .exe, imagen Docker, etc.). |

**Integración de CI en un IDE (ej. Eclipse):**
- Plugins como **Hudson/Jenkins** o **Mylyn** se integran en Eclipse.
- Permiten ver el estado de las builds directamente desde el IDE sin salir al navegador.
- Se pueden configurar notificaciones de build fallida dentro del entorno.

> **CI vs CD**: CI es la práctica de integrar y probar frecuentemente. CD (Continuous Delivery) extiende CI para que cada cambio pueda ser liberado a producción (manual o automáticamente).

---

## 4.3. Documentación. Uso de comentarios. Alternativas

La documentación es el texto escrito que acompaña a los proyectos. Es un requisito importante en proyectos comerciales.

### Tipos de documentación

| Tipo | Contenido |
|------|-----------|
| **De las especificaciones** | Según **IEEE 830**: introducción, descripción de información (hardware/software), descripción funcional, descripción del comportamiento, criterios de validación (rendimiento, pruebas, respuesta esperada). |
| **Del diseño** | Estructura interna del programa: implementación, clases, métodos, objetos. |
| **Del código fuente** | Comentarios en el código para claridad. |
| **De usuario final** | Cómo usar las aplicaciones del proyecto. |

**Documentación del código fuente:**
- Dos reglas: todos los programas poseen errores; todos los programas sufren modificaciones.
- Al documentar: explicar qué realiza una clase/método y por qué y para qué.
- Herramientas: PHPDoc, PHPDocumentor, **Javadoc**, JSDoc.

### 4.3.1. Uso de Javadoc en Eclipse

Herramienta de Java que extrae y genera documentación en **formato HTML** a partir del código fuente. El código y la documentación están en el mismo fichero.

**Tipos de comentarios:**

| Tipo | Sintaxis | Uso |
|------|----------|-----|
| **De línea** | `// comentario` | Termina en la misma línea |
| **De bloque** | `/* comentario */` | Varias líneas |
| **De documentación Javadoc** | `/** ... */` | Cada línea precedida por `*`. Antes de declaración de clase, campo, método o constructor. Puede contener **etiquetas HTML** y **tags**. |

**Etiquetas Javadoc** (precedidas por `@`):

| Etiqueta | Descripción | Ámbito |
|----------|-------------|--------|
| `@author` | Autor de la clase | Solo clases |
| `@version` | Versión de la clase | Solo clases |
| `@see` | Referencia a otra clase | — |
| `@param` | Descripción del parámetro | Una por cada parámetro |
| `@return` | Descripción de lo que devuelve | Solo si no es `void` |
| `@throws` | Descripción de la excepción que puede propagar | Una por cada tipo de excepción |
| `@since` | Número de versión del producto | — |

**Generar documentación en Eclipse:**
1. Menú **Project → Generate Javadoc**.
2. **Javadoc Command**: ruta del ejecutable `javadoc.exe`.
3. Elegir proyecto y clases a documentar.
4. Privacidad: **Private** documenta todos los miembros (públicos, privados y protegidos).
5. Indicar carpeta de destino para el HTML.
6. **Next** → poner título del documento y seleccionar como mínimo: **barra de navegación** e **índice**.

---

## Preguntas frecuentes de test (repaso rápido)

1. **¿Refactorizar es lo mismo que optimizar?** → No. Optimizar suele introducir dificultad al código.
2. **¿Principal razón para refactorizar?** → Código duplicado (duplicated code).
3. **¿Qué bad smell es cuando un método usa más elementos de otra clase que de la suya?** → Envidia de funcionalidad (feature envy).
4. **¿Cómo se llama cuando una clase se modifica por diferentes motivos no relacionados?** → Cambio divergente (divergent change).
5. **¿Qué hace Extract Method?** → Convierte un bloque de código en un método.
6. **¿Qué hace Pull Up?** → Pasa un método de una subclase a una superclase.
7. **¿Qué hace Pull Down?** → Pasa un método de una superclase a una subclase.
8. **¿Qué hace Rename?** → Cambia el nombre de un identificador y actualiza todas las referencias.
9. **¿Qué patrón permite comunicar dos clases con interfaces diferentes?** → Adapter (patrón estructural).
10. **¿Qué patrón delimita a una el número de instancias de una clase?** → Singleton (patrón creacional).
11. **¿Qué patrón permite moverse por elementos de forma secuencial?** → Iterator (patrón de comportamiento).
12. **¿Qué es el trunk?** → Línea principal del desarrollo del proyecto.
13. **¿HEAD es...?** → La última versión/revisión.
14. **¿Diferencia entre checkout y export?** → Checkout vincula la copia con el repositorio; export no.
15. **¿Qué es un commit?** → Confirmar los cambios locales para integrarlos al repositorio.
16. **¿Cuándo ocurre un conflicto en SVN?** → Cuando dos usuarios modifican el mismo archivo y las mismas líneas.
17. **¿Qué hay que hacer para resolver un conflicto en SVN?** → Mark as Merged. Si no, no deja validar.
18. **¿Qué es GIT?** → Herramienta de control de versiones de código libre.
19. **¿Característica distintiva de GIT?** → Su modelo de ramificación.
20. **¿Qué norma recoge recomendaciones para documentación de software?** → IEEE 830.
21. **¿Qué etiqueta Javadoc describe un parámetro?** → `@param`.
22. **¿Qué etiqueta Javadoc describe lo que devuelve un método?** → `@return` (solo si no es void).
23. **¿Qué etiqueta Javadoc es solo para clases?** → `@author` y `@version`.
24. **¿En Eclipse, cómo se genera Javadoc?** → Project → Generate Javadoc.
25. **¿Qué son los tags en control de versiones?** → Copias del proyecto para obtener una versión que no se modifique (versiones finalizadas).
26. **¿Qué son los branches?** → Copias del tronco modificadas para obtener un producto final distinto.
27. **¿Qué es la fusión (merge)?** → Unir cambios de uno o varios archivos en una única revisión.
28. **¿Qué significa update?** → Integrar cambios del repositorio en la copia local.
29. **¿Qué es la integración continua (CI)?** → Práctica de integrar cambios frecuentemente con compilación y pruebas automáticas para detectar errores rápido.
30. **¿Cuál es el objetivo principal de la CI?** → Detectar y corregir errores de integración lo antes posible.
31. **¿Cuál es la herramienta de CI más popular?** → Jenkins (open source, configurable con plugins).
32. **¿Qué herramienta de CI está integrada en GitHub?** → GitHub Actions (workflows definidos en YAML).
33. **¿Qué es un pipeline?** → Secuencia de etapas automatizadas (build → test → deploy).
34. **¿Qué es un artefacto en CI?** → Resultado de la build: JAR, WAR, .exe, imagen Docker.
35. **¿Diferencia entre CI y CD?** → CI: integración + pruebas frecuentes. CD: entrega/despliegue continuo a producción.
36. **¿Qué significa CD (Continuous Delivery)?** → Cada cambio está listo para liberarse a producción (despliegue manual o automático).
