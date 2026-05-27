# Tema 5 — Diagramas de clases (UML) (Resumen para examen tipo test)

---

## Introducción al UML

**UML** (Lenguaje de Modelado Unificado) es un lenguaje gráfico para **visualizar, especificar y documentar** cada parte del desarrollo de software. Sirve para modelar sistemas de software, hardware u organizaciones.

**Versiones:**
- **UML 1.x**: desde finales de los 90.
- **UML 2.x**: desde ~2005. Define **13 tipos de diagramas** divididos en 2 categorías:

| Categoría | Diagramas |
|-----------|-----------|
| **De estructura** (estática) | Clases, objetos, componentes, estructura compuesta, paquetes, despliegue |
| **De comportamiento** (dinámica) | Casos de uso, actividad, máquinas de estado, interacción (secuencia, comunicación, tiempos, vista global) |

> Los diagramas de interacción forman parte de los diagramas de comportamiento. ✅ Verdadero.

---

## 7.1. Objetos

Un **objeto** es la **instancia de una clase**. Está formado por:
- **Atributos** (valores)
- **Métodos** (acciones y reacciones a mensajes)
- **Identidad propia** (lo distingue de los demás)

Una **clase** es un conjunto de objetos con estructura y comportamiento comunes.

### Principios del modelo orientado a objetos (OO)

| Principio | Definición |
|-----------|-----------|
| **Abstracción** | Características esenciales de un objeto que lo distinguen. Indica qué trabajo realiza y cómo se comunica, sin mostrar la implementación. |
| **Encapsulación** | Agrupa elementos de la misma entidad. Separa la parte interna (inaccesible para otros) de la externa (accesible). **Oculta** métodos y atributos a otros objetos (privados). |
| **Modularidad** | Capacidad de dividirse en pequeños módulos independientes. |
| **Jerarquía / Herencia** | Propiedad que permite que clases tengan propiedades de una clase superior. **Clase padre o superclase** → **clase hija o subclase**. La subclase hereda todos los métodos y atributos. |
| **Polimorfismo** | Dos objetos de distintas clases pueden responder a métodos del mismo nombre con distinto comportamiento encapsulado. Responden a una **interfaz común** (marcada por la herencia). |
| **Tipificación** | Definición precisa de un objeto. Objetos de diferentes tipos no se pueden intercambiar. |
| **Concurrencia** | Propiedad de un objeto que está activo respecto de otro que no lo está. |
| **Persistencia** | Propiedad de un objeto que trasciende en el tiempo y/o espacio. |

---

## 7.2. Diagramas de clases

Representación **gráfica y estática** de la estructura general de un sistema. Muestra las clases y sus relaciones en forma de bloques.

**Elementos del diagrama:**
- **Clases** → atributos, métodos y visibilidad.
- **Relaciones** → asociación, herencia, agregación, composición y dependencia.

### 7.2.1. Clases

Unidad básica que contiene toda la información de un objeto. Se representa con un **rectángulo dividido en 3 partes:**

```
┌─────────────────┐
│ Nombre de clase │  ← Parte superior
├─────────────────┤
│ Atributos       │  ← Parte central (puede omitirse)
├─────────────────┤
│ Métodos         │  ← Parte inferior (puede omitirse)
└─────────────────┘
```

**Visibilidad de atributos y métodos:**

| Símbolo | Tipo | Acceso |
|---------|------|--------|
| **+** | **Public** | Desde cualquier sitio |
| **-** | **Private** | Solo desde la propia clase |
| **#** | **Protected** | Desde la misma clase y desde subclases (clases derivadas) |
| **~** | **Package** | Visible dentro del mismo paquete |

> Por defecto: métodos → **public**, atributos → **private**.

**Atributos**: propiedades de la clase.
**Métodos**: implementaciones de un servicio de la clase que muestran un comportamiento común.

### 7.2.2. Relaciones

Los objetos se vinculan entre sí mediante **asociaciones**. Cada relación tiene un **nombre** y una **multiplicidad** (cardinalidad) que representa el número de instancias de una clase que se relaciona con las instancias de otra.

**Notación de multiplicidad:**

| Notación | Significado |
|----------|-------------|
| `1` | Una y solo una vez |
| `0..1` | Cero o una vez |
| `0..*` | De cero a varias veces |
| `1..*` | De una a varias veces |
| `M..N` | Entre M y N veces |

**Tipos de relaciones:**

---

#### 1. Asociación

Puede ser **unidireccional** o **bidireccional**:
- **Bidireccional**: se recorre en ambos sentidos entre las dos clases.
- **Unidireccional**: la clase destino **no sabe** de la existencia de la clase origen. La clase origen contiene un objeto de la clase destino. La navegabilidad es solo en un sentido.

**Asociación reflexiva**: una clase se asocia consigo misma (une instancias de una misma clase). Ej: un empleado puede ser jefe de otros empleados.

**Clase asociación**: cuando la asociación necesita información adicional, se crea una clase intermedia. Ej: entre CLIENTE y ARTÍCULO se crea la clase COMPRA con atributos como `unidades` y `fecha`.

---

#### 2. Herencia (Generalización/Especialización)

Organiza las clases de forma jerárquica. La **superclase** generaliza y las **subclases** especializan. La subclase **hereda** todos los atributos y métodos de la superclase.

Se representa con una **flecha triangular** apuntando a la superclase:

```
   PERSONAS
   +dni: char
   +f_nac: date
      △
 ┌────┴────┐
ALUMNOS    EMPLEADOS
+id_matricula  +NSS: int
+curso: string +salario: double
```

---

#### 3. Composición (asociación fuerte)

Un objeto está compuesto por otros objetos. La **supresión del objeto compuesto comporta la supresión de los componentes**. Cardinalidad: uno a varios.

Se representa con una línea y un **rombo lleno** ◆ en el lado del compuesto:

```
ORDENADOR ◆────── 1..* TECLADO
         ◆────── 1..* DISCOS
         ◆────── 1    PLACA BASE
         ◆────── 1    MEMORIA
```

Si se destruye el ordenador, se destruyen sus componentes.

---

#### 4. Agregación (asociación débil)

Los componentes **pueden ser compartidos** por varios compuestos y la destrucción de uno **no implica la eliminación del resto**. Es más frecuente que la composición.

Se representa con una línea y un **rombo vacío** ◇ en el lado del compuesto:

```
EMPRESA ◇──── 1..* EMPLEADOS
```

Si se destruye la empresa, los empleados (como concepto) no se destruyen.

---

#### 5. Dependencia

Relación unidireccional donde una clase **utiliza** a otra. Características:
- La clase A usa/conoce a la clase B.
- Todo cambio en B puede afectar a A.
- A conoce la existencia de B, pero al revés **no**.

Se representa con línea discontinua y flecha:

```
IMPRESORA - - - - -▷ DOCUMENTO
```

> Pregunta típica: "La clase A depende de B, por lo que A no conoce la existencia de B" → **Falso** (es al revés: A sí conoce a B, B no conoce a A).

---

### Resumen comparativo de relaciones

| Relación | Flecha / Símbolo | ¿El todo destruye las partes? | ¿Partes compartidas? |
|----------|------------------|-------------------------------|---------------------|
| **Asociación** | Línea simple | No aplica | Según multiplicidad |
| **Herencia** | Flecha triangular △ | No aplica | No aplica |
| **Composición** | Rombo **lleno** ◆ | **Sí** | **No** |
| **Agregación** | Rombo **vacío** ◇ | **No** | **Sí** |
| **Dependencia** | Línea discontinua ▷ | No aplica | No aplica |

---

### Memoria rápida: composición vs agregación

| Diferenciador | Composición | Agregación |
|---------------|-------------|------------|
| Fuerza | Fuerte | Débil |
| Rombo | Lleno ◆ | Vacío ◇ |
| Vida de las partes | Muere con el todo | Sobrevive al todo |
| Ejemplo | Ordenador → Teclado | Empresa → Empleados |

---

## 7.3. Herramientas para el diseño de diagramas

### 7.3.1. Papyrus para Eclipse

Plugin de modelado UML de código abierto. Soporta todos los diagramas UML.

**Características:**
- Código abierto basado en Eclipse.
- Proporciona editores de diagramas para **UML2** y **SysML**.
- Soporte de perfil de usuario.
- Personalización potente definida por el usuario.

**Paneles principales de Papyrus:**
1. **Panel principal**: colocar elementos del diagrama.
2. **Panel del proyecto**: estructura del proyecto.
3. **Panel de propiedades**: valores de propiedades de elementos.
4. **Panel de nodes y edges**: elegir elementos (clases, interfaces, paquetes) y relaciones.

**Modificadores de clase en Papyrus:**
- **Is Abstract**: indica si la clase es abstracta.
- **Is Active**: indica si la clase es activa (posee objetos activos que realizan procesos).

**Otras herramientas UML:** ArgoUML, StarUML, Modelio (todas válidas).

---

### 7.3.2. Generación de código en Papyrus

Proceso para generar código Java a partir del diagrama de clases:
1. Clic derecho sobre el archivo UML → **New → Other → EFM Generator Model**
2. Seleccionar proyecto e importar diagrama UML
3. Cargar (load) el diagrama y habilitar opciones
4. Se genera un archivo `.genmodel`
5. Clic derecho sobre `.genmodel` → **Generate Editor Code** → genera la estructura del proyecto en Java

---

### Ingeniería inversa y generación automática de código

La **ingeniería inversa** en software es el proceso de analizar un programa para entender su estructura y funcionamiento sin tener acceso al código fuente original. En el contexto de UML:
- A partir de código fuente existente se pueden **generar diagramas de clases** automáticamente (ingeniería inversa).
- A partir de diagramas de clases se puede **generar código** automáticamente (ingeniería directa).

**Técnicas relevantes:**
- **Descompilación**: transformar código binario ejecutable en código fuente de alto nivel. Herramientas: Ghidra, Jadx.
- **Desensamblado**: convertir código máquina en código ensamblador. Herramientas: IDA Pro, Radare2.

---

## Preguntas frecuentes de test (repaso rápido)

1. **¿Qué es UML?** → Lenguaje gráfico para visualizar, especificar y documentar el desarrollo de software.
2. **¿Cuántos tipos de diagramas define UML 2.0?** → 13 tipos, divididos en 2 categorías (estructura y comportamiento).
3. **¿Los diagramas de interacción son de estructura o de comportamiento?** → De comportamiento.
4. **¿Qué es un objeto?** → Instancia de una clase. Tiene atributos, métodos e identidad propia.
5. **¿Qué es la abstracción?** → Características esenciales que distinguen un objeto sin mostrar la implementación.
6. **¿Qué es la encapsulación?** → Ocultar métodos y atributos a otros objetos (privados). Separa parte interna de la externa.
7. **¿Qué es la herencia?** → Una subclase hereda atributos y métodos de la superclase.
8. **¿Qué es el polimorfismo?** → Dos objetos de distintas clases responden a métodos del mismo nombre con distinto comportamiento.
9. **¿Qué significa el símbolo '+'?** → Visibilidad **public** (accesible desde cualquier sitio).
10. **¿Qué significa el símbolo '-'?** → Visibilidad **private** (solo desde la propia clase).
11. **¿Qué significa el símbolo '#'?** → Visibilidad **protected** (misma clase y subclases).
12. **¿Qué significa el símbolo '~'?** → Visibilidad **package** (mismo paquete).
13. **¿Por defecto, visibilidad de métodos y atributos?** → Métodos: public. Atributos: private.
14. **¿Qué significa `1..*` en multiplicidad?** → De una a varias veces.
15. **¿Qué significa `0..1`?** → Cero o una vez.
16. **¿Composición (rombo lleno) vs Agregación (rombo vacío)?** → Composición: fuerte, partes mueren con el todo. Agregación: débil, partes sobreviven.
17. **¿En la dependencia, quién conoce a quién?** → La clase origen conoce a la destino. La destino NO conoce a la origen.
18. **¿Qué es una asociación reflexiva?** → Una clase se asocia consigo misma.
19. **¿Qué es una clase asociación?** → Clase creada cuando una asociación necesita atributos adicionales.
20. **¿Qué es Papyrus?** → Plugin de modelado UML de código abierto para Eclipse.
21. **¿Se puede generar código Java desde un diagrama de clases en Papyrus?** → Sí, mediante EFM Generator Model y Generate Editor Code.
22. **¿Otras herramientas UML?** → ArgoUML, StarUML, Modelio.
23. **¿Qué es la ingeniería inversa en UML?** → Generar diagramas de clases a partir de código fuente existente.
