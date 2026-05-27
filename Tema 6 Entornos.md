# Tema 6 — Diagramas de comportamiento (UML) (Resumen para examen tipo test)

---

## 8.1. Tipos y campo de aplicación

Los diagramas de comportamiento muestran **el comportamiento dinámico de un sistema**, modelando cómo responde a eventos y acciones a lo largo del tiempo. Se clasifican en:

| Diagrama | Descripción |
|----------|-------------|
| **Casos de uso** | Describe el comportamiento del sistema desde el punto de vista del usuario |
| **Actividad** | Muestra pasos, puntos de decisión y bifurcaciones (parecido a diagramas de flujo) |
| **Estado** | Muestra estados de un objeto y transiciones de un estado a otro |
| **Secuencia** | Muestra interacción de unos objetos con otros a lo largo del tiempo |
| **Comunicación** | Interacciones entre elementos en tiempo de ejecución |
| **Tiempos** | Define comportamiento de objetos en una escala de tiempo |
| **Vista global de interacción** | Cooperación entre otros diagramas de interacción |

---

## 8.2. Diagramas de casos de uso

Modelan el sistema desde el **punto de vista del usuario**. Se usan para obtener los **requisitos de software** en la fase de **análisis**.

**Objetivos:**
1. Definir los requisitos funcionales y operativos del sistema.
2. Proporcionar una descripción clara de cómo el usuario interactúa con el sistema.
3. Facilitar una base para la validación de las pruebas.

Se usa un **lenguaje sencillo** y debe describir todas las formas de utilizar el sistema.

### 8.2.1. Elementos del diagrama

| Elemento | Representación | Descripción |
|----------|---------------|-------------|
| **Actor** | Monigote (stick figure) | Agente externo que interactúa con el sistema. No se representa la interacción entre actores. |
| **Caso de uso** | Óvalo / elipse con texto | Unidad funcional del sistema. Iniciado por un actor. |
| **Relación** | Línea continua | Relación bidireccional entre actor y caso de uso. |
| **Límite del sistema** | Rectángulo | Delimita el sistema. Opcional. |

El nombre del caso de uso debe coincidir con el **objetivo del actor principal** (quien normalmente lo inicia).

### 8.2.2. Identificar actores

**Reglas para definir actores:**
- Son siempre **externos** al sistema.
- Interactúan **directamente** con el sistema.
- Representan **roles** (personas, sistemas o dispositivos).
- Necesitan un nombre que describa su función.
- Una misma persona/elemento puede desempeñar **varios roles** como actores distintos.
- **Pueden no ser personas** (otros sistemas, dispositivos...). ✅ Verdadero.

### 8.2.3. Identificar casos de uso

Hay que entender el funcionamiento del sistema, buscar los actores y saber cómo lo usarán.

**Plantilla de documentación de un caso de uso:**

| Campo | Descripción |
|-------|-------------|
| **ID** | Identificador [CU_XX] |
| **Nombre** | Nombre del caso de uso |
| **Descripción** | Qué se espera del caso de uso |
| **Actores** | Principales (activan el sistema) y secundarios (usan el CU una vez iniciado) |
| **Precondiciones** | Condiciones que deben cumplirse antes de empezar |
| **Curso normal** | Pasos para que finalice correctamente (tabla Actor-Software) |
| **Postcondiciones** | Condiciones que se cumplen al finalizar |
| **Excepciones / Alternativas** | Errores o situaciones alternativas |

### 8.2.4. Relaciones en diagramas de casos de uso

| Relación | Notación | Descripción | ¿El extendido sabe del que extiende? |
|----------|----------|-------------|--------------------------------------|
| **Asociación** | Línea continua | Comunicación entre actor y caso de uso | — |
| **Include** `<<include>>` | Flecha discontinua con estereotipo | Un CU base incorpora explícitamente el comportamiento de otro. Sirve para **compartir funcionalidad común** entre varios CU. | Sí |
| **Extend** `<<extend>>` | Flecha discontinua con estereotipo | Un CU extiende la funcionalidad de otro añadiendo pasos. **No es indispensable** que ocurra. Ofrece un valor extra. | **No** (el extendido no sabe nada del que extiende) |
| **Generalización** | Flecha triangular △ | Un CU hijo hereda el comportamiento del padre. Especificación de un CU más general. | — |

---

**Diferencia clave `<<include>>` vs `<<extend>>`:**

| Criterio | `<<include>>` | `<<extend>>` |
|----------|---------------|--------------|
| Obligatoriedad | **Obligatorio** (siempre se ejecuta) | **Opcional** (añade valor extra) |
| Dirección | El base incluye al incluido | El extendido extiende al base |
| Uso típico | Compartir pasos comunes entre varios CU | Añadir comportamiento condicional/extra |

**Ejemplo `<<include>>`:** "Comprobar mecánica" y "Comprobar documentación" se incluyen en "Comprar coche segunda mano" (siempre se ejecutan).

**Ejemplo `<<extend>>`:** "Pago con tarjeta" y "Pago metálico" extienden "Pagar factura" (son opciones alternativas, no siempre se ejecutan).

**Ejemplo de generalización:** "Buscar libros" y "Buscar CD" heredan de "Buscar productos".

---

### 8.2.5. Herramienta: Papyrus

Mismo proceso que para diagramas de clases: elegir diagrama de casos de uso, usar panel **nodes** (actores, casos de uso) y **links** (`<<extend>>`, `<<include>>`, generalización).

---

## 8.3. Diagramas de interacción

### 8.3.1. Diagramas de secuencia

Muestra gráficamente los **eventos que fluyen de los actores del sistema**. Se parte de los casos de uso. Dos dimensiones:
- **Vertical**: representa el **tiempo**.
- **Horizontal**: representa los **roles** de la interacción.

**Elementos principales:**

| Símbolo | Nombre | Función |
|---------|--------|---------|
| `sd Nombre` | **Marco** | Da borde visual al diagrama. Etiqueta `sd` + nombre. |
| `─────` | **Línea de vida** | Representa a un participante. Línea vertical bajo el rectángulo del objeto. |
| Monigote | **Actor** | Rol del usuario. |
| → (flecha rellena) | **Mensaje síncrono** | El emisor **espera** la respuesta antes de continuar. |
| → (flecha abierta) | **Mensaje asíncrono** | El emisor **continúa** sin esperar respuesta. Usado en sistemas multihilos. |
| ← - - - (discontinua) | **Mensaje de retorno** | Confirmación. **Opcional**. |
| Rectángulo fino | **Activación** | Tiempo durante el cual se ejecuta una función/método. Opcional. |

**Mensaje síncrono vs asíncrono:**
- **Síncrono**: el emisor no recibe el control hasta que el receptor ha finalizado la ejecución.
- **Asíncrono**: el emisor continúa trabajando tras enviarlo. Típico de procesos concurrentes.

**Creación y destrucción de objetos:**
- **Creación**: mensaje que termina en el objeto creado. Puede llevar `<<create>>`.
- **Destrucción**: finaliza la línea de vida con una **"X" grande**. Puede llevar `<<destroy>>`.
- **Autodelegación** (mensaje reflexivo): un objeto se envía un mensaje a sí mismo. La flecha vuelve a la misma línea de vida.

**Alternativas y bucles (fragmentos combinados):**

| Operador | Descripción |
|----------|-------------|
| `opt` | Ejecuta el contenido si se cumple la **condición**. |
| `alt` | Varias **alternativas**. Cada zona tiene una condición. La parte `else` se ejecuta si ninguna se cumple. |
| `loop` | **Bucle**: repite el contenido mientras se cumpla la condición. |

Ejemplo `alt`: Médico pide info de paciente → si autorización OK devuelve datos, si no, lanza error.

---

### 8.3.2. Diagramas de comunicación

Cada objeto se representa con una **caja**. Las relaciones entre objetos con líneas y los mensajes con flechas. Muestra la **misma información** que el de secuencia, pero se centra en el **contexto y organización general** de los objetos.

> **Diferencia clave**: el diagrama de secuencia se centra en el **orden temporal**; el de comunicación, en las **relaciones estructurales** entre objetos.

**Elementos:**

| Símbolo | Nombre | Descripción |
|---------|--------|-------------|
| `objeto:Clase` | **Objeto/Rol** | Rectángulo con nombre y clase |
| Línea | **Enlace** | Conecta dos objetos. Puede tener varios mensajes numerados. |
| `1:Mensaje()` | **Mensaje** | Flecha dirigida con nombre y número de secuencia. |

**Numeración de mensajes:**
- **Numeración simple**: 1, 2, 3, 4... Sin anidamiento.
- **Numeración decimal**: 1, 1.1, 1.2, 2, 2.1... Para mostrar **anidamiento** de operaciones.

**Iteración y alternativas:**
- **Iteración**: `*[condición]` después del número de secuencia. Ej: `2: *[i=0...m] Servir(int)`.
- **Alternativa**: mismo número de secuencia con subsecuencias distintas para cada camino.

---

## 8.4. Diagramas de estados

Modelan cómo **evoluciona el sistema** a través de transiciones de un estado a otro, basado en **eventos**.

**Ejemplo: Microondas**
```
Espera → Potencia completa → Establecer tiempo → En preparación → Funcionando → Terminar
```

Cada estado puede tener:
- **Nombre del estado**
- **Acciones internas**: `Do: acción` (actividad que se realiza mientras se está en el estado)
- **Acciones de entrada**: `entry/acción`
- **Acciones de salida**: `exit/acción`

**Conceptos:**
- **Estado**: situación en la que se encuentra un objeto.
- **Evento**: ocurrencia que dispara una transición.
- **Transición**: paso de un estado a otro provocado por un evento.
- **Estado inicial**: círculo relleno ⬤.
- **Estado final**: círculo con borde + círculo relleno interior.

> Pregunta típica: "La máquina de estados almacena el estado de un objeto en un instante, el inicio se marca con un círculo relleno y la máquina ilustra los distintos escenarios de un CU" → **Todas correctas**.

---

## 8.5. Diagramas de actividades

Modelan el **flujo de control** de las distintas actividades. Desde el punto de vista de diseño: conjunto de **líneas y nodos**. Desde el punto conceptual: cómo pasa el control de unas clases a otras para conseguir un fin.

### 8.5.1. Estados de actividad y de acción

| Elemento | Representación | Descripción |
|----------|---------------|-------------|
| **Estado de acción** | Rectángulo simple | Acción simple: `Preparar un pedido`. Acción compuesta: `Contador := contador * 10`. |
| **Estado de actividad** | Rectángulo (puede descomponerse) | Puede tener subactividades. Puede interrumpirse. Acciones adicionales: `entry/` y `exit/`. |

### 8.5.2. Transiciones

Paso de un estado a otro. El flujo de control debe **empezar y terminar**:
- ⬤ **Estado inicial** (círculo relleno)
- ◉ **Estado final** (círculo con círculo interior)

### 8.5.3. Bifurcaciones y caminos

El flujo de control no siempre es secuencial. Se usa el **rombo** para bifurcaciones. En cada transición de salida se indica una **expresión booleana** que se evalúa al llegar. Las expresiones deben ser **excluyentes** y cubrir todos los casos.

Ejemplo: `ComprarProducto(id)` → si `HayStock` → `HacerFactura()`, si `NoHayStock` → `HacerPedidoProductos()`.

**División y unión**: para tareas **concurrentes** (barras horizontales gruesas):
- **División** (fork): una transición se divide en varias paralelas.
- **Unión** (join): varias transiciones convergen en una.

### 8.5.4. Calles (swimlanes)

Cuando intervienen diferentes organizaciones/departamentos, se modelan en **calles** separadas. Cada calle tiene su propio nombre y grupo.

**Componentes básicos de un diagrama de actividades:** nodos de decisión, flujos de control, nodo terminal → **Todas correctas**.

> "Un flujo de control tiene que ser siempre secuencial" → **Falso** (puede presentar caminos alternativos).

---

## Resumen comparativo de diagramas de comportamiento

| Diagrama | ¿Qué modela? | Cuándo usarlo |
|----------|-------------|---------------|
| **Casos de uso** | Requisitos funcionales desde el punto de vista del usuario | Fase de análisis |
| **Secuencia** | Interacción entre objetos ordenada en el tiempo | Diseño detallado de un CU |
| **Comunicación** | Misma info que secuencia, pero centrado en relaciones | Visión estructural de la interacción |
| **Estados** | Ciclo de vida de un objeto. Transiciones por eventos | Objetos con comportamiento complejo |
| **Actividad** | Flujo de control. Decisiones, bifurcaciones, concurrencia | Modelar procesos de negocio |

---

## Preguntas frecuentes de test (repaso rápido)

1. **¿Cuántos tipos de diagramas de comportamiento hay en UML 2.0?** → 7 (casos de uso, actividad, estado, secuencia, comunicación, tiempos, vista global de interacción).
2. **¿En qué fase se usan los casos de uso?** → Fase de **análisis** (para obtener requisitos).
3. **¿Qué es un actor?** → Agente externo al sistema. Puede ser persona, sistema o dispositivo.
4. **¿Pueden los actores no ser personas?** → Verdadero. Pueden ser otros sistemas o dispositivos.
5. **¿Con qué se representa un actor?** → Un monigote (stick figure).
6. **¿Con qué se representa un caso de uso?** → Un óvalo/elipse con texto descriptivo.
7. **¿Qué hace `<<include>>`?** → Un CU base incorpora obligatoriamente el comportamiento de otro.
8. **¿Qué hace `<<extend>>`?** → Un CU extiende opcionalmente la funcionalidad de otro.
9. **¿El CU extendido sabe del CU que lo extiende?** → **No**. El extendido no sabe nada del que lo extiende.
10. **Diferencia clave entre `<<include>>` y `<<extend>>`** → Include es obligatorio, Extend es opcional.
11. **"Pedir factura" tras "Compra producto" → ¿cómo se relacionan?** → "Pedir factura" extiende de "compra producto".
12. **En el diagrama de secuencia, ¿qué representa la dimensión vertical?** → El **tiempo**.
13. **¿Qué es la línea de vida?** → Línea vertical bajo cada objeto que describe la interacción en el tiempo.
14. **Mensaje síncrono vs asíncrono** → Síncrono: espera respuesta. Asíncrono: continúa sin esperar.
15. **¿Qué pasa cuando se envía un mensaje síncrono?** → El emisor no recibe el control hasta que el receptor ha finalizado.
16. **¿Cómo se representa la destrucción de un objeto en secuencia?** → Con una **"X" grande** al final de la línea de vida.
17. **¿Qué hacen los operadores `opt`, `alt`, `loop`?** → `opt`: condicional simple. `alt`: alternativas. `loop`: bucle.
18. **¿En qué se diferencia el diagrama de comunicación del de secuencia?** → Comunicación se centra en relaciones estructurales; secuencia en el orden temporal.
19. **¿Numeración decimal en comunicación?** → Para mostrar anidamiento de operaciones (1, 1.1, 1.2, 2...).
20. **¿Qué indica `*[condición]` en un mensaje de comunicación?** → Iteración (repetición).
21. **¿Para qué sirve el diagrama de estados?** → Muestra la evolución de un objeto a través de transiciones por eventos.
22. **¿Qué componentes tiene un diagrama de actividades?** → Estados de acción/actividad, transiciones, bifurcaciones (rombos), nodos inicial y final.
23. **¿Qué son las calles en un diagrama de actividades?** → División por organizaciones/departamentos.
24. **¿Para qué se usan las barras de división y unión?** → Para tareas **concurrentes/paralelas** (fork y join).
25. **¿El flujo de control siempre es secuencial?** → **Falso**. Puede presentar caminos alternativos y bifurcaciones.
