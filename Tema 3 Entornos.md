# Tema 3 — Diseño y realización de pruebas (Resumen para examen tipo test)

---

## 3.1. Planificación de pruebas

**Caso de prueba**: conjunto de entradas, condiciones de ejecución y resultados esperados, definido para conseguir un objetivo particular de prueba.

### Conceptos clave

| Término | Definición | Ejemplo |
|---------|-----------|---------|
| **Precondición** | Condición que debe cumplir un conjunto de parámetros antes de la prueba. Ayuda a descartar casos innecesarios. | En una división: el divisor debe ser distinto de 0 |
| **Postcondición** | Condición que cumplirá el valor devuelto tras la ejecución. Se prueba mediante **aserciones**. | El resultado debe ser positivo |
| **Aserción** | Predicado incluido en el código por el programador donde se asegura que siempre se cumplirá en ese punto. | `assert (total % 2 == 1);` |

### Técnicas de diseño de pruebas

| Técnica | Enfoque |
|---------|---------|
| **Caja blanca** | Valida la **estructura interna** del programa. Se tiene acceso al código fuente. |
| **Caja negra** | Basada en los **requisitos funcionales** sin mirar el código interno. Solo se observan entradas y salidas. |

> Ambas técnicas NO son excluyentes y pueden combinarse para descubrir distintos tipos de error.

---

### 3.1.1. Pruebas de caja blanca

Examen exhaustivo de los detalles procedimentales del código. Se analizan todas las posibilidades.

**Objetivos:**
- Ejecutar al menos una vez **todos los caminos** de cada módulo.
- Ejecutar todas las sentencias al menos una vez.
- Ejecutar todas las decisiones lógicas en su parte **verdadera y falsa**.
- Ejecutar todos los bucles en sus **límites**.
- Usar todas las estructuras de datos internas para asegurar su validez.

> En la práctica, recorrer TODOS los casos es **inviable** (ej: 3 condiciones con 100 valores = 1.000.000 de posibilidades). Lo que se hace es analizar un conjunto de **caminos independientes** y crear casos de prueba para esos caminos.

---

### 3.1.2. Pruebas de caja negra

También llamada **prueba de comportamiento**. Se realiza sobre la interfaz sin conocer la estructura interna ni el código fuente. Busca demostrar que las funciones son operativas.

**Errores que busca:**
- Errores de interfaz, en estructuras de datos o en bases de datos externas.
- Funcionalidades erróneas en inicio o finalización del programa.

**Técnicas de caja negra:**
- **Clases de equivalencia**
- **Análisis de valores límite**

---

## 3.2. Estrategias de pruebas de software. Automatización de pruebas

Las estrategias de prueba se representan como una **espiral** con los siguientes niveles (de dentro hacia fuera):

| Nivel | Descripción | Objetivo |
|-------|-------------|----------|
| **1. Prueba de unidad** | La unidad más pequeña: el **módulo**. Centro de la espiral. | Eliminar errores en la interfaz o lógica interna |
| **2. Prueba de integración** | Construye la estructura uniendo módulos ya probados. | Verificar que los módulos funcionan **conjuntamente** |
| **3. Prueba de validación** | Realizada por el **usuario** en el entorno final. | Cumplir el documento de requisitos |
| **4. Prueba del sistema** | El software se prueba como un **todo**. | Cada elemento funciona de forma eficaz |

---

### 3.2.1. Prueba de unidad

Comprueba cada **módulo** individualmente. Utiliza **ambas técnicas** (caja blanca y caja negra). Se prueba sobre:
- Interfaz del módulo
- Estructura de datos locales (integridad)
- Condiciones límite
- Caminos independientes de la estructura de control
- Caminos de manejo de errores

**Herramientas:** JUnit, CPPUnit, PHPUnit.

#### JUnit

Herramienta de pruebas automatizadas integrada en Eclipse. Pruebas sobre una clase independientemente del resto.

**Métodos de comprobación de JUnit** (todos devuelven `void`):

| Método | Función |
|--------|---------|
| `assertTrue(boolean expresion)` | Comprueba que la expresión sea `true` |
| `assertFalse(boolean expresion)` | Comprueba que la expresión sea `false` |
| `assertEquals(valorEsperado, valorReal)` | Comprueba que el valor esperado sea igual al valor real |
| `assertNull(Object objeto)` | Comprueba que el objeto sea `null` |
| `assertNotNull(Object objeto)` | Comprueba que el objeto NO sea `null` |
| `assertSame(objEsperado, objReal)` | Comprueba que sean el **mismo** objeto |
| `assertNotSame(objEsperado, objReal)` | Comprueba que NO sean el mismo objeto |
| `fail()` | Hace que la prueba falle |

> Todos tienen versión con `String mensaje` como primer parámetro: si falla, se lanza ese mensaje.

**Anotaciones de JUnit:**

| Anotación | Función | Cantidad |
|-----------|---------|-----------|
| `@Before` | Se ejecuta **antes** de cada método de prueba | Puede haber varios |
| `@After` | Se ejecuta **después** de cada método de prueba | Puede haber varios |
| `@BeforeClass` | Se ejecuta al **principio** de todas las pruebas | Solo **un** método |
| `@AfterClass` | Se ejecuta al **finalizar** todas las pruebas | Solo **un** método |

**Pruebas parametrizadas:**
- Ejecutar una prueba varias veces con distintos valores.
- Pasos:
  1. Añadir `@RunWith(Parameterized.class)` a la clase de prueba.
  2. Declarar un parámetro por cada tipo de prueba y un constructor con esos argumentos.
  3. Usar `@Parameters` en el método que devuelve la lista de valores.

> Si el IDE no incluye JUnit: descargar `junit.jar` y `hamcrest-core.jar` de https://junit.org/junit5/

---

### 3.2.2. Prueba de integración

Comprueba la interacción de los distintos módulos del programa. Los módulos pueden funcionar individualmente, pero aquí se comprueba que funcionan **correctamente en conjunto**.

**Enfoques:**

| Enfoque | Descripción | Inconveniente |
|---------|-------------|---------------|
| **No incremental (Big Bang)** | Se prueba cada módulo por separado y luego todos juntos de golpe | Muchos errores detectados, difícil corrección |
| **Incremental** | El programa se crea y prueba en pequeñas secciones | — |

**Estrategias incrementales:**

| Estrategia | Descripción |
|------------|-------------|
| **Ascendente** (bottom-up) | Se empieza por los módulos más bajos del programa |
| **Descendente** (top-down) | Se empieza por el módulo principal, descendiendo en la jerarquía de control |

**Recorridos:**
- **En profundidad**: M1 → M2 → M5 → M8
- **En anchura**: Nivel 1 (M2, M3, M4) → Nivel 2 (M5, M6, M7)

---

### 3.2.3. Prueba de validación

Comienza cuando:
1. El software ya está ensamblado y se han corregido errores.
2. Las acciones ya son visibles para el usuario.
3. Se cumple el documento de especificación de requisitos.

Se usa técnica de **caja negra**.

| Tipo | Quién la realiza | Dónde | Observaciones |
|------|-----------------|-------|---------------|
| **Prueba alfa** | Cliente/usuario | En el lugar de **desarrollo** | Con observación del desarrollador, que registra los errores |
| **Prueba beta** | Usuarios finales | En su lugar de **trabajo** | **Sin** el desarrollador. El usuario registra errores y los comunica |

---

### 3.2.4. Prueba del sistema

Varias pruebas que ejercitan en profundidad el software como un todo:

| Prueba | Descripción |
|--------|-------------|
| **De recuperación** | Se fuerza el fallo del software y se comprueba que la recuperación es correcta |
| **De seguridad** | Se comprueba la protección frente a acciones ilegales y los mecanismos de control |
| **De resistencia (stress)** | Se lleva el sistema al límite de recursos con cargas masivas. Comprueba los extremos |

---

## 3.3. Pruebas de código: cobertura, valores límite y clases de equivalencia

### 3.3.1. Prueba del camino básico (caja blanca)

Técnica que permite obtener la medida de la complejidad lógica del sistema mediante el **grafo de flujo**.

**Elementos del grafo de flujo:**

| Elemento | Definición |
|----------|-----------|
| **Nodo** | Círculo que representa una o más sentencias procedimentales (sin bifurcaciones) |
| **Arista / enlace** | Flecha que representa el flujo de control. Termina en un nodo |
| **Región** | Área delimitada por aristas y nodos. **El área exterior también es una región** |
| **Nodo predicado** | Nodo que contiene una condición. De él salen **dos aristas** dependiendo de la condición |

**Complejidad ciclomática V(G)**

Métrica que mide la complejidad lógica de un programa y establece el número mínimo de casos de prueba para ejecutar todas las sentencias al menos una vez.

**Se calcula de 3 formas:**
1. **V(G) = número de regiones del grafo**
2. **V(G) = aristas − nodos + 2**
3. **V(G) = nodos predicado + 1**

**Evaluación del riesgo:**

| V(G) | Evaluación |
|------|------------|
| 1 – 10 | Programas sencillos, sin mucho riesgo |
| 11 – 20 | Programas más complejos, riesgo moderado |
| 21 – 50 | Programas complejos, alto riesgo |
| > 50 | Programas **no testeables**, muy alto riesgo |

**Obtención de casos de prueba:**
- Último paso de la prueba del camino básico.
- Se construyen casos de prueba que fuercen la ejecución de cada camino.
- Se establecen las condiciones de los nodos predicado adecuadamente.

---

### 3.3.2. Partición o clases de equivalencia (caja negra)

Método que divide los valores de entrada en **clases de equivalencia**. Se examina cada condición de entrada y se divide en grupos.

**Tipos de clases:**
- **Clases válidas**: valores de entrada válidos.
- **Clases no válidas**: valores de entrada no válidos.

> Se asumen riesgos, ya que solo se prueba con un conjunto de valores representativos, no con todos.

**Ejemplos de partición:**

| Tipo de entrada | Clases válidas | Clases no válidas |
|-----------------|----------------|-------------------|
| Rango [10...20] | 1 clase: valor en rango (15) | 2 clases: por debajo (8) y por encima (30) |
| Conjunto {1,3,5,7} | 1 clase: valor del conjunto (3) | 2 clases: por abajo (0) y por arriba (10) |
| Condición booleana "debe ser letra" | 1 clase: evaluado como cierto ('T') | 1 clase: evaluado como falso ($) |
| Conjunto de valores admitidos | Tantas clases como admitidos | 1 clase: valor no admitido |

---

### 3.3.3. Análisis de valores límite (caja negra)

Extensión de las clases de equivalencia. Se basa en que **suelen ocurrir más errores en los valores extremos** de los campos de entrada. También se aplica a las condiciones de **salida**.

**Reglas:**
1. Si se especifica un **rango** de valores → casos de prueba para los límites y para valores justo por encima y por debajo. Ej: rango [5..15] → probar **5, 15, 4 y 16**.
2. Si se especifica un **número de valores** → similar: probar el mínimo, el máximo y uno más/menos.
3. Para la **condición de salida** → aplicar regla 1.
4. Para la condición de salida → aplicar regla 2 (sin generar valores fuera de rango).
5. Si la **estructura interna** posee límites → diseñar casos para el primer y último elemento.

> Ejemplo pregunta: rango de entradas [0-5] → probar **-1, 0, 5 y 6**.

---

## 3.4. Pruebas funcionales, estructurales y de regresión

| Tipo | Descripción | Técnica |
|------|-------------|---------|
| **Pruebas funcionales** | Definidas a partir de la documentación. Valoran el comportamiento externo. Aplicables a cualquier nivel. | Caja negra |
| **Pruebas estructurales** | Indican si las estrategias de prueba se han llevado correctamente. Si encajan, la arquitectura es correcta. | — |
| **Pruebas de regresión** | Volver a probar una parte del sistema tras haber sido modificada. Se realizan sobre componentes **ya probados**. Objetivo: descubrir fallos introducidos por los cambios. | — |

---

## 3.5. Herramientas de depuración de código

**Herramientas linter**: detectan código confuso o incompatible, errores de programación del análisis sintáctico que realiza el compilador.

Detectan fallos como:
- Uso incorrecto de variables
- Condiciones o bucles mal formulados
- Cálculos erróneos
- **Bad smells**

---

## 3.6. Documentación de incidencias y dobles de prueba

### 3.6.1. Documentación de incidencias

Una **incidencia** es cualquier desviación entre el resultado esperado y el resultado real obtenido durante las pruebas. Documentarlas correctamente es esencial para el seguimiento y la depuración.

**Información que debe incluir una incidencia:**

| Campo | Descripción |
|-------|-------------|
| **ID / Código** | Identificador único de la incidencia |
| **Título / Resumen** | Descripción breve del problema |
| **Descripción detallada** | Pasos para reproducir el error, datos de entrada, resultado esperado vs. obtenido |
| **Severidad** | Crítica, alta, media, baja. Impacto en el sistema |
| **Prioridad** | Urgencia de resolución |
| **Estado** | Abierta, asignada, en progreso, resuelta, cerrada, reabierta |
| **Entorno de prueba** | SO, versión del software, navegador, hardware, etc. |
| **Evidencias** | Capturas de pantalla, logs, trazas de error |
| **Responsable** | Persona asignada a la resolución |
| **Fecha** | Creación, modificación, cierre |

**Ciclo de vida de una incidencia:**
1. **Abierta** → se detecta y registra.
2. **Asignada** → se asigna a un desarrollador.
3. **En progreso** → se está trabajando en la solución.
4. **Resuelta** → se ha corregido.
5. **Cerrada** → el tester verifica la corrección.
6. **Reabierta** → si la solución no es válida, vuelve a abrirse.

**Herramientas de gestión de incidencias:** JIRA, Bugzilla, Redmine, Mantis, Trello.

### 3.6.2. Dobles de prueba (Test Doubles)

Los **dobles de prueba** son objetos que sustituyen a componentes reales durante las pruebas unitarias, permitiendo **aislar** el módulo bajo prueba de sus dependencias externas (bases de datos, APIs, servicios, etc.).

| Tipo | Descripción | ¿Qué hace? |
|------|-------------|-----------|
| **Dummy** | Objeto que se pasa pero **nunca se usa**. Solo rellena parámetros. | Pasar un `null` o un objeto vacío para cumplir la firma del método. |
| **Fake** | Implementación simplificada y funcional del componente real. | Una BD en memoria en lugar de la BD real. |
| **Stub** | Devuelve respuestas **predefinidas** a las llamadas. No tiene lógica. | Siempre devuelve el mismo valor para una misma llamada. |
| **Spy** | Stub que además **registra** información sobre cómo fue llamado. | Registra cuántas veces se llamó, con qué parámetros, etc. |
| **Mock** | Objeto preprogramado con **expectativas**. Verifica que se llama como se esperaba. Fallan si no se cumplen. | "Espero que el método X se llame exactamente 1 vez con el parámetro Y". |

**Diferencia clave:**
- **Stub**: se centra en el **estado** (qué valor devuelve). Verificación indirecta.
- **Mock**: se centra en el **comportamiento** (cómo se interactúa). Verificación directa.

**Frameworks para dobles de prueba:**
- **Java**: Mockito, EasyMock, JMock
- **.NET**: Moq, NSubstitute
- **PHP**: PHPUnit (incluye mocks), Mockery
- **JavaScript**: Sinon.js, Jest

**Ventajas de los dobles de prueba:**
- Aíslan la unidad bajo prueba de sus dependencias.
- Permiten probar escenarios difíciles de reproducir (fallos de red, excepciones, timeouts).
- Aceleran las pruebas (no requieren BD, servicios externos).
- Permiten probar unidades cuyo componente real aún no está desarrollado.

---

## 3.7. Calidad del software

### 3.7.1. Normas y certificaciones

**ISO/IEC 25000** (SQuaRE: Software Product Quality Requirements and Evaluation): conjunto de reglas comunes para evaluar la calidad del software.

| División | Área |
|----------|------|
| ISO/IEC 2500n | Gestión de Calidad |
| ISO/IEC 2501n | Modelo de Calidad |
| ISO/IEC 2502n | Medición de Calidad |
| ISO/IEC 2503n | Requisitos de Calidad |
| ISO/IEC 2504n | Evaluación de Calidad |
| ISO/IEC 25050–25099 | Estándares de extensión SQuaRE |

---

### 3.7.2. Medidas de calidad — Métricas de Halstead

Desarrolladas por Maurice Halstead (años 80). Basadas en contar operadores y operandos.

**Valores base:**

| Símbolo | Significado |
|---------|-------------|
| **n1** | Número de operadores **únicos** |
| **n2** | Número de operandos **únicos** |
| **N1** | Número **total** de ocurrencias de operadores |
| **N2** | Número **total** de ocurrencias de operandos |

**Cálculos derivados:**

| Métrica | Fórmula | Significado |
|---------|---------|-------------|
| **Longitud** | **N = N1 + N2** | Tamaño del programa. Mide mejor que el conteo de líneas |
| **Volumen** | **V = N × log₂(n)** donde n = n1 + n2 | A mayor n con misma N, más difícil de entender y mantener |
| **Dificultad** | **D = (n1 × N2) / (n2 × 2)** | Proporcional al número de operadores únicos. Mismos operandos reutilizados = más errores |
| **Esfuerzo** | **E = V × D** | Proporcional al volumen y a la dificultad |
| **Nivel** | **L = 1 / D** | Inversamente proporcional a la dificultad. Programa de bajo nivel = más errores |

**Otras métricas de mantenimiento:**
- Número de solicitudes de mantenimiento correctivo.
- Tiempo requerido para análisis del producto.
- Tiempo requerido para implementar cambios.
- Número de peticiones de cambio.

---

## Preguntas frecuentes de test (repaso rápido)

1. **Una precondición en una división...** → El divisor debe ser distinto de 0.
2. **¿Qué es una postcondición?** → Condición que cumplirá el valor devuelto, se prueba con aserciones.
3. **¿Prueba de caja blanca?** → Valida la estructura interna, se tiene acceso al código fuente.
4. **¿Prueba de caja negra?** → Basada en requisitos funcionales sin ver el código interno.
5. **`assertTrue(mensaje, expresion)` ¿qué hace?** → Comprueba que la expresión sea `true`. Si no lo es, lanza el mensaje.
6. **¿`@Before` vs `@BeforeClass`?** → `@Before`: antes de cada prueba (varios permitidos). `@BeforeClass`: al principio de todas (solo uno).
7. **¿Qué es la integración Big Bang?** → Integración no incremental donde todos los módulos se prueban juntos.
8. **Diferencia entre integración ascendente y descendente** → Ascendente: desde módulos más bajos. Descendente: desde el módulo principal.
9. **¿Prueba alfa vs beta?** → Alfa: desarrollador presente, en lugar de desarrollo. Beta: desarrollador ausente, en lugar de trabajo del usuario.
10. **¿La prueba beta la realiza el desarrollador junto al cliente?** → Falso (es sin el desarrollador).
11. **¿Qué es un nodo predicado?** → Nodo con una condición del que salen dos aristas.
12. **¿Cuántas regiones tiene un grafo? Incluyendo el área exterior** → El área exterior cuenta como una región más.
13. **V(G) = aristas − nodos + 2** → Fórmula de complejidad ciclomática.
14. **¿Programas con V(G) > 50?** → No testeables, muy alto riesgo.
15. **¿Clases de equivalencia válidas y no válidas?** → Válidas: valores correctos. No válidas: valores incorrectos.
16. **Si rango [0-5], ¿qué valores probar en valores límite?** → -1, 0, 5, 6.
17. **¿Qué son las pruebas de regresión?** → Volver a probar tras modificaciones sobre componentes ya probados.
18. **¿Qué son los linters?** → Herramientas que detectan código confuso o incompatible (errores sintácticos).
19. **¿Qué es SQuaRE?** → ISO/IEC 25000, normas para evaluar calidad del software.
20. **N = N1 + N2 ¿qué calcula?** → La **longitud** del programa (métrica de Halstead).
21. **Esfuerzo E = V × D ¿de quién es esta métrica?** → Halstead.
22. **¿Qué es una incidencia?** → Cualquier desviación entre el resultado esperado y el real durante las pruebas.
23. **¿Qué estados tiene el ciclo de vida de una incidencia?** → Abierta → Asignada → En progreso → Resuelta → Cerrada → Reabierta.
24. **¿Diferencia entre severidad y prioridad?** → Severidad: impacto técnico. Prioridad: urgencia de resolución.
25. **¿Qué es un stub?** → Objeto que devuelve respuestas predefinidas sin lógica real. Se centra en el estado.
26. **¿Qué es un mock?** → Objeto con expectativas preprogramadas. Verifica comportamiento (cómo se interactúa). Fallan si no se cumplen.
27. **¿Diferencia entre stub y mock?** → Stub: verificación indirecta (estado). Mock: verificación directa (comportamiento).
28. **¿Qué es un fake?** → Implementación simplificada pero funcional (ej: BD en memoria).
29. **¿Qué es un spy?** → Stub que además registra información sobre cómo fue llamado (veces, parámetros).
30. **¿Qué es un dummy?** → Objeto que se pasa pero nunca se usa, solo rellena parámetros.
31. **¿Framework Java para mocks?** → Mockito, EasyMock, JMock.
