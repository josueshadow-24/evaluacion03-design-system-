# DS-SaludTec — Sistema de Diseño Móvil

![Figma](https://img.shields.io/badge/Figma-Design%20System-F24E1E?style=for-the-badge)
![WCAG 2.2 AA](https://img.shields.io/badge/Accessibility-WCAG%202.2%20AA-1557B0?style=for-the-badge)
![Design Tokens](https://img.shields.io/badge/DTCG%20Spec-2025.10-2E7D32?style=for-the-badge)
![Estado](https://img.shields.io/badge/Estado-Completado-0F438C?style=for-the-badge)

Sistema de diseño atómico accesible para aplicaciones móviles de salud (**SaludTec**), construido en Figma con variables semánticas (`Primitives`, `Tokens`, `Spacing`, `Radius`), escala tipográfica modular, componentes maestros con Auto Layout (`Button`, `Input`, `Card`), validación de accesibilidad bajo **WCAG 2.2 AA** y exportación estructurada bajo el estándar oficial **Design Tokens Format Module 2025.10**.

* **Archivo maestro en Figma (modo lectura):** [Abrir DS-Moso-Eval03 en Figma](https://www.figma.com/design/bVs5rOR8iLD1VbCfKtAPhY/DS-Moso-Eval03?node-id=3-2&t=MmuRwVP98nP4dJa3-1)
* **Archivo de tokens DTCG 2025.10:** [`tokens/tokens.json`](tokens/tokens.json)

---

## Tabla de Contenidos

1. [Pregunta 1: Fundamentos, Tokens y Contraste WCAG 2.2 AA](#1-pregunta-1-fundamentos-visuales--paleta-de-color-y-design-tokens)
2. [Pregunta 2: Componente Maestro `Button` y Auto Layout](#2-pregunta-2-tipografía-espaciado-y-componente-button)
3. [Pregunta 3: Componentes `Input` y `Card`, y Pantalla `Reservar cita`](#3-pregunta-3-componentes-input-y-card-y-pantalla-de-prueba-reservar-cita)
4. [Pregunta 4: Arquitectura del Sistema (Mermaid), Especificación DTCG 2025.10, Bitácora de IA y Conclusión](#4-pregunta-4-arquitectura-del-sistema-mermaid-especificación-dtcg-202510-bitácora-de-ia-y-conclusión)
5. [Checklist de Verificación del Laboratorio (8 Criterios)](#5-checklist-de-verificación-del-laboratorio-8-criterios)
6. [Conclusión](#6-conclusión)

---

## 1. Pregunta 1: Fundamentos visuales – Paleta de color y design tokens

### 1.1 Inventario de interfaz y propuesta de unificación

| Categoría | Valores encontrados | N.° de variantes | Valor propuesto para el sistema |
| :--- | :--- | :---: | :--- |
| **Azules de marca / enlaces** | `#2B7BD6` (Reservar), `#1A73E8` (Confirmar), `#3D8BFD` (Enlaces) | 3 | `#1557B0` (`brand/600` primario accesible) y `#1E6AD4` (`brand/500` enlaces/hover) |
| **Colores de estado** | `#E53935` (Cancelar / Error), `#43A047` (Disponible / Éxito) | 2 | `#C62828` (`red/700` error accesible) y `#2E7D32` (`green/800` éxito accesible) |
| **Grises de texto** | `#222222`, `#1A1A1A`, `#333333` (Títulos), `#9E9E9E` (Texto de ayuda) | 4 | `#1A1A1A` (`neutral/900` títulos/cuerpo) y `#595959` (`neutral/600` texto secundario/ayuda) |
| **Bordes de inputs** | `#D9D9D9`, `#CCCCCC` (sobre `#FFFFFF`) | 2 | `#757575` (`neutral/500` borde por defecto ≥ 3:1) y `#1557B0` (foco) |
| **Tamaños de texto** | `13 · 14 · 15 · 17 · 18 · 22 · 26 · 30 px` | 8 | Escala modular base 16 px (razón 1.25): `12, 14, 16, 20, 24, 32, 40 px` |
| **Radios de borde** | `4 px`, `6 px`, `8 px`, `12 px` | 4 | `4 px` (`radius/sm`), `8 px` (`radius/md`) y `12 px` (`radius/lg`) |

> **Conclusión del inventario:** Haciendo una auditoría exhaustiva del sistema actual, detecté patrones de fragmentación muy claros: encontramos 3 azules de marca sin jerarquía definida, 4 grises de texto que fallaban en contraste y hasta 8 tamaños tipográficos arbitrarios. Este desorden no es solo visual; obliga a los desarrolladores a adivinar qué valor usar en cada caso. Para solucionarlo, unifiqué todos estos estilos en tokens semánticos y escalas estandarizadas. El resultado es un sistema que garantiza consistencia visual, cumple con la accesibilidad WCAG 2.2 AA y centraliza el mantenimiento en toda la app SaludTec, eliminando la incertidumbre.

---

### 1.2 Auditoría de Contraste Antes del Rediseño (WebAIM Contrast Checker)

| Combinación | Contraste | Umbral exigido | ¿Cumple? |
| :--- | :---: | :---: | :---: |
| Botón "Reservar": `#FFFFFF` sobre `#2B7BD6` | **4.27 : 1** | 4.5 : 1 (WCAG 1.4.3) | **No** *(Falla — "parece correcta" visualmente, pero no alcanza 4.5:1)* |
| Botón "Confirmar": `#FFFFFF` sobre `#1A73E8` | **4.57 : 1** | 4.5 : 1 (WCAG 1.4.3) | **Sí** |
| Botón "Cancelar": `#FFFFFF` sobre `#E53935` | **4.32 : 1** | 4.5 : 1 (WCAG 1.4.3) | **No** *(Falla por margen estrecho)* |
| Badge "Disponible": `#FFFFFF` sobre `#43A047` | **3.37 : 1** | 4.5 : 1 (WCAG 1.4.3) | **No** *(Falla)* |
| Títulos: `#222222` sobre `#FFFFFF` | **15.91 : 1** | 4.5 : 1 (WCAG 1.4.3) | **Sí** |
| Títulos: `#1A1A1A` sobre `#FFFFFF` | **17.40 : 1** | 4.5 : 1 (WCAG 1.4.3) | **Sí** |
| Títulos: `#333333` sobre `#FFFFFF` | **12.63 : 1** | 4.5 : 1 (WCAG 1.4.3) | **Sí** |
| Texto de ayuda: `#9E9E9E` sobre `#FFFFFF` | **2.68 : 1** | 4.5 : 1 (WCAG 1.4.3) | **No** *(Falla grave)* |
| Borde de input: `#D9D9D9` sobre `#FFFFFF` | **1.41 : 1** | 3.0 : 1 (WCAG 1.4.11) | **No** *(Falla grave)* |
| Borde de input: `#CCCCCC` sobre `#FFFFFF` | **1.61 : 1** | 3.0 : 1 (WCAG 1.4.11) | **No** *(Falla grave)* |
| Enlaces: `#3D8BFD` sobre `#FFFFFF` | **3.35 : 1** | 4.5 : 1 (WCAG 1.4.3) | **No** *(Falla)* |

![Evidencia WebAIM Botón Reservar](img/p1-webaim-antes-1.png)
![Evidencia WebAIM Borde Input](img/p1-webaim-antes-2.png)

---

### 1.3 Arquitectura de Variables (`Primitives` → `Tokens`) y Contrastes Corregidos

| Elemento Reemplazado | Token Semántico | Alias Primitivo | Combinación Nueva | Contraste Nuevo | Umbral Exigido | ¿Cumple? |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| Botón "Reservar" | `color/bg/primary` | `blue/600` | `#FFFFFF` sobre `#1557B0` | **6.94 : 1** | 4.5 : 1 (WCAG 1.4.3) | **Sí** |
| Botón "Cancelar" | `color/feedback/error` | `red/700` | `#FFFFFF` sobre `#C62828` | **5.62 : 1** | 4.5 : 1 (WCAG 1.4.3) | **Sí** |
| Badge "Disponible" | `color/feedback/success` | `green/800` | `#FFFFFF` sobre `#2E7D32` | **5.13 : 1** | 4.5 : 1 (WCAG 1.4.3) | **Sí** |
| Texto de ayuda | `color/text/muted` | `neutral/600` | `#595959` sobre `#FFFFFF` | **7.00 : 1** | 4.5 : 1 (WCAG 1.4.3) | **Sí** |
| Borde de input | `color/border/default` | `neutral/500` | `#757575` sobre `#FFFFFF` | **4.60 : 1** | 3.0 : 1 (WCAG 1.4.11) | **Sí** |
| Enlaces | `color/text/brand` | `blue/600` | `#1557B0` sobre `#FFFFFF` | **6.94 : 1** | 4.5 : 1 (WCAG 1.4.3) | **Sí** |

![Colección Tokens con Alias](img/p1-variables-alias.png)
![Evidencia WebAIM Azul Primario Corregido](img/p1-webaim-despues.png)

---

### 1.4 Justificación: Token Semántico vs. Primitivo vs. Hexadecimal

Uno de los principios clave que aplico en el sistema de diseño es vincular los componentes exclusivamente a tokens semánticos (como color/bg/primary) y nunca a tokens primitivos (blue/700) ni a códigos hexadecimales crudos (#1557B0). La razón es simple: el token semántico desacopla la intención funcional del componente de su representación visual específica. Pongamos un ejemplo práctico: si SaludTec decide cambiar su color corporativo de azul institucional a verde clínico (#0F766E), al estar usando color/bg/primary, solo necesito actualizar una referencia en la colección de Tokens para que todos los botones primarios, enlaces y estados activos se actualicen automáticamente en segundos. En cambio, si los componentes estuvieran vinculados a blue/700, el nombre dejaría de tener sentido semántico (tendríamos un "azul" pintado de verde) y me tocaría reasignar manualmente cada capa. Peor aún, si usara hexadecimales crudos, tendría que buscar y reemplazar cada instancia pantalla por pantalla, lo que generaría inconsistencias y deuda técnica. Otro beneficio clave aparece cuando agrego un modo Dark. Los tokens semánticos me permiten añadir una segunda columna de modo (Light/Dark) dentro de la colección de Tokens, donde color/bg/surface pasa de neutral/0 (#FFFFFF) a neutral/900 (#121212) sin tocar una sola variante de los componentes. Si usara primitivos o hexadecimales directos, la adaptación automática de contraste entre modos sería imposible y terminaría rompiendo la legibilidad de la interfaz.

---

### 1.5 Prueba de Escalabilidad

Para probar la robustez del sistema de tokens, hice un cambio drástico: modifiqué el primitivo blue/600 de su azul original (#1557B0) a un verde clínico (#0F766E). El resultado fue inmediato: todas las capas vinculadas al token semántico color/bg/primary en las pantallas de Cover y Fundamentos se actualizaron solas, sin que yo tuviera que editar un solo componente a mano.
Pero no me quedé solo con lo visual. Validé la nueva combinación en WebAIM y el contraste entre el texto blanco (#FFFFFF) y el nuevo fondo verde fue de 5.47:1. Esto pasa con creces el requisito de WCAG 1.4.3 (≥ 4.5:1), lo que me confirmó que el sistema no solo es escalable, sino que mantiene la accesibilidad por defecto. Una vez demostrada la eficacia del token, restablecí el color institucional original (#1557B0), que de por sí tiene un contraste excelente de 6.94:1.

![Prueba de Escalabilidad Antes](img/p1-escalabilidad-antes.png)
![Prueba de Escalabilidad Después](img/p1-escalabilidad-despues.png)


## 2. Pregunta 2: Tipografía, Espaciado y Componente Button

### 2.1 Escala Modular Tipográfica y Mapeo de Tamaños

Fórmula de escala modular con base $16\text{ px}$ y razón $r = 1.25$ (*Major Third*): $\text{Tamaño}(n) = 16 \times 1.25^n$

* **$n = -2$ (`Caption`):** $16 \times 1.25^{-2} = 10.24\text{ px} \rightarrow \mathbf{12\text{ px}}$ *(mínimo legible en móvil)*
* **$n = -1$ (`Body/Small`):** $16 \times 1.25^{-1} = 12.80\text{ px} \rightarrow \mathbf{14\text{ px}}$
* **$n = 0$ (`Body/Base`):** $16 \times 1.25^{0} = \mathbf{16\text{ px}}$
* **$n = 1$ (`Heading/H4`):** $16 \times 1.25^{1} = \mathbf{20\text{ px}}$
* **$n = 2$ (`Heading/H3`):** $16 \times 1.25^{2} = 25.00\text{ px} \rightarrow \mathbf{24\text{ px}}$
* **$n = 3$ (`Heading/H2`):** $16 \times 1.25^{3} = 31.25\text{ px} \rightarrow \mathbf{32\text{ px}}$
* **$n = 4$ (`Heading/Display`):** $16 \times 1.25^{4} = 39.06\text{ px} \rightarrow \mathbf{40\text{ px}}$

> **Justificación del redondeo:** Uno de los principios fundamentales que apliqué en el sistema tipográfico fue trabajar sobre una retícula espacial de 4 puntos. Me di cuenta de que usar valores decimales como 31.25 px o 39.06 px genera problemas serios: provoca renderizado subpíxel borroso en distintas densidades de pantalla y desalinea completamente el ritmo vertical del diseño.
Para solucionarlo, ajusté todos los tamaños de fuente a números enteros (20, 24, 32, 40 px) y los interlineados a múltiplos exactos de 4 px (16, 20, 24, 28, 32, 40, 48 px). El resultado es que cada bloque de texto ahora encaja con precisión matemática dentro de los componentes con Auto Layout, sin sorpresas de renderizado ni desalineaciones.

| Tamaño actual del prototipo | Estilo asignado en `DS-SaludTec` | Justificación técnica |
| :---: | :--- | :--- |
| **13 px** | `Caption` (`12 px / 16 px` Regular) | Se unifica con la base inferior de la retícula de 4 px para etiquetas secundarias y metadatos, eliminando tamaños impares fuera de escala. |
| **14 px** | `Body/Small` (`14 px / 20 px` Regular) | Coincide con el paso $n = -1$ redondeado; se estandariza para textos de ayuda (*helper text*), descripciones de tarjetas y subtítulos. |
| **15 px** | `Body/Base` (`16 px / 24 px` Regular) o `Label/Button` (`14–16 px` SemiBold) | `15 px` es un tamaño híbrido innecesario; los párrafos principales suben a `16 px` para mejorar legibilidad móvil y evitar zoom automático en iOS, mientras las etiquetas de botón usan `14 px` o `16 px` SemiBold. |
| **17 px** | `Body/Base` (`16 px / 24 px` Regular) | Diferencia imperceptible de `1 px` respecto a la base; se absorbe en `16 px` para mantener consistencia en campos de entrada (`Input`) y cuerpo de texto. |
| **18 px** | `Heading/H4` (`20 px / 28 px` SemiBold) | Se eleva a `20 px` ($n = 1$) para marcar una jerarquía clara entre el texto base (`16 px`) y los encabezados de sección o nombres de médicos en las tarjetas (`Card`). |
| **22 px** | `Heading/H3` (`24 px / 32 px` SemiBold) | Se ajusta al paso exacto $n = 2$ (`24 px`) para subtítulos principales de vista y bloques destacados, respetando la retícula de 4 px. |
| **26 px** | `Heading/H2` (`32 px / 40 px` Bold) | Se consolida en `32 px` ($n = 3$) para títulos de pantalla en móvil, logrando contraste tipográfico claro sin saltos intermedios arbitrarios. |
| **30 px** | `Heading/H2` (`32 px / 40 px` Bold) | Diferencia redundante de `2 px` respecto a `32 px`; se unifica en `32 px` (reservando `40 px` `Heading/Display` solo para métricas clave o pantallas de bienvenida). |

### 2.2 Fundamentos Tipográficos, Espaciado y Elevación

Se registraron los **8 Text Styles** basados en la familia `Inter`, las colecciones `Spacing` (`space/4` a `space/48`) y `Radius` (`radius/sm`, `radius/md`, `radius/lg`), además del efecto `Elevation/1` (`X: 0, Y: 2, Blur: 8, Spread: 0, #1A1A1A al 8%`).

![Estilos y Colecciones Spacing/Radius](img/p2-styles-variables.png)
![Documentación Cover y Fundamentos](img/p1-fundamentos-tokens.png)
![Specimen Tipográfico](img/p1-fundamentos-tokens-2.png)
![Escala de Espaciado y Radios](img/p1-fundamentos-tokens-3.png)

---

### 2.3 Diagnóstico del botón heredado

| N.° | Problema detectado | Consecuencia técnica y de accesibilidad (WCAG) | Solución aplicada en `DS-SaludTec` |
| :---: | :--- | :--- | :--- |
| **1** | **Falta de Auto Layout y ancho fijo (`180 px`)** | Si una etiqueta cambia de `"Reservar"` a `"Confirmar cita médica"`, el texto se desborda o queda descentrado. | Activar **Auto Layout horizontal** con ancho *Hug contents*, relleno horizontal `space/16` y vertical `space/12`. |
| **2** | **Altura de `36 px` (área táctil insuficiente)** | Incumple el mínimo táctil cómodo en dispositivos móviles y **WCAG 2.2 AA (2.5.8 Target Size Minimum)**. | Establecer altura mínima táctil de **`44 px`**. |
| **3** | **Contraste insuficiente (`4.27:1`) y color hardcoded (`#2B7BD6`)** | Incumple **WCAG 1.4.3** (`4.5:1` mínimo para texto normal) y dificulta el mantenimiento global. | Vincular relleno a **`color/bg/primary`** (`#1557B0`, contraste **`6.94:1`**) y texto a **`color/text/on-primary`**. |
| **4** | **Ausencia de estados (`Hover`, `Focus`, `Disabled`) y radio fuera de escala (`6 px`)** | Sin foco visible viola **WCAG 2.4.7**; sin `Disabled` no comunica bloqueo; `6 px` rompe la retícula de `4 px`. | Crear **Component Set `Button`** con **12 variantes** (`Variant` × `State`), radio **`radius/md` (`8 px`)** y anillo `Focus` de `2 px` con **`color/border/focus`**. |

---

### 2.4 Componente Maestro `Button` (12 Variantes y Propiedades)

Se reconstruyó el botón con **Auto Layout horizontal** (`Shift + A`), ancho `Hug contents`, altura `44 px`, relleno horizontal `space/24` (`24 px`), relleno vertical `space/12` (`12 px`), `gap: space/8` (`8 px`) y radio `radius/md` (`8 px`).

* **Matriz de variantes ($3 \times 4 = 12$):** `Type` (`Primary`, `Secondary`, `Ghost`) × `State` (`Default`, `Hover`, `Focus`, `Disabled`).
* **Propiedades de componente configuradas:** `Label` (*Text*), `Show icon` (*Boolean*) e `Icon` (*Instance swap* entre `Icon/Calendar` e `Icon/Arrow`).
* **Accesibilidad:** El estado `Focus` incorpora un anillo exterior de `2 px` vinculado a `color/border/focus` (**WCAG 2.4.7**).

![Componente Maestro Button 12 Variantes y Propiedades](img/p2-button-propiedades.png)

---

### 2.5 Prueba de Auto Layout (`Fixed` vs. `Hug contents` y WCAG 2.5.8)

Para probar cómo se comportan los botones en la práctica, hice una prueba cambiando la etiqueta corta 'Reservar' por un texto más largo como 'Confirmar reserva de cita médica'. Esto me permitió ver en acción la diferencia entre usar Fixed y Hug contents.
Con el enfoque Fixed (el botón original de 180 × 36 px sin Auto Layout), el ancho es rígido. Al insertar el texto largo, este termina desbordándose o cortándose, lo que rompe la legibilidad y me obligaría a redimensionar el botón manualmente en cada pantalla.
En cambio, al usar Hug contents, el botón se adapta dinámicamente. El sistema calcula el ancho real de los elementos (el ícono de 16 px, el espacio y el texto) y le suma automáticamente el padding horizontal de 24 px a cada lado. Así, el botón crece de forma fluida y proporcional sin deformarse ni ocultar información.
Además, esto me ayudó a cumplir con las normas de accesibilidad. La WCAG 2.2 AA (Criterio 2.5.8) exige un área mínima de 24 × 24 px para evitar clicks accidentales. Como mi botón tiene 44 px de altura y su ancho es dinámico (llegando a unos ~290 px con el texto largo), cumplo de sobra con la norma y con la recomendación ergonómica de 44 × 44 px para interfaces móviles de salud.


![Prueba de Auto Layout Fixed vs Hug](img/p2-autolayout-prueba.png)

---

### 2.6 Auditoría y Verificación de Pasos de IA (`help.figma.com`)

Al solicitar a un modelo de IA los pasos para construir un *Component Set* con propiedades (`Text`, `Boolean` e `Instance swap`) y variantes en Figma, se contrastó cada instrucción con la interfaz actual (Figma UI3) y la documentación oficial en `help.figma.com`, detectando **4 errores** que fueron corregidos durante la ejecución:

| Paso sugerido por la IA | Error detectado en Figma UI3 / `help.figma.com` | Corrección aplicada |
| :--- | :--- | :--- |
| **1. "Selecciona los botones y pulsa `Ctrl + Alt + K` para crear un Component Set"** | **Atajo incorrecto / función distinta:** `Ctrl + Alt + K` (`Cmd + Option + K` en Mac) crea un **Componente principal individual**, no un conjunto de variantes (*Component Set*). | Se crearon los componentes individuales y se seleccionaron en conjunto para pulsar **`Combine as variants`** en el panel derecho (**Design**). |
| **2. "Ve al menú `Assets > Variants > Add Property` en la barra superior"** | **Menú inexistente:** La pestaña `Assets` del panel izquierdo sirve únicamente para buscar e insertar instancias de componentes ya creados, no para editar propiedades. | Con el *Component Set* `Button` seleccionado, se usó el botón **`+`** de la sección **Properties** en el **panel derecho (Design)**. |
| **3. "Para vincular la etiqueta del botón, abre `Text > Variables > Create String Property`"** | **Ruta y concepto erróneos:** Las *Local Variables* gestionan tokens globales del sistema, mientras que el contenido editable por instancia se configura como **Component Property**. | Se seleccionó el nodo de texto dentro de las variantes, se fue al bloque **Content** del panel derecho, se pulsó el ícono **Apply text property** y se creó la propiedad **`Label`**. |
| **4. "Activa el anillo de foco en `Effects > Focus Ring`"** | **Función inexistente:** El panel `Effects` de Figma solo ofrece *Drop shadow*, *Inner shadow*, *Layer blur* y *Background blur*; no existe un efecto nativo llamado `Focus Ring`. | Se construyó el indicador de foco mediante un **Outside Stroke de `2 px`** vinculado al token semántico **`color/border/focus`** (**WCAG 2.4.7**). |

## 3. Pregunta 3: Componentes `Input` y `Card`, y Pantalla de Prueba (`Reservar cita`)

### 3.1 Componente Maestro `Input` (5 Estados y 5 Propiedades)

Se construyó el componente `Input` con **Auto Layout vertical** (ancho fijo `342 px` para ajustarse a contenedores móviles de `390 px` con padding lateral de `24 px`, `gap: space/4`), compuesto por tres bloques: `Label`, caja interactiva `Field` (altura fija `44 px` cumpliendo **WCAG 2.5.8**, relleno `color/bg/surface`, radio `radius/md`) y fila inferior `Helper` (`gap: space/4`).

* **Variantes (`State`):** `Default`, `Focus`, `Filled`, `Error` y `Disabled`.
* **Propiedades configuradas:** `Label` (*Text*), `Placeholder` (*Text*), `Helper` (*Text*), `Show helper` (*Boolean*) y `Show icon` (*Boolean*).
* **Accesibilidad en estado `Error` (WCAG 2.2 AA — Criterio 1.4.1 *Uso del color*):** El estado de error no depende exclusivamente del borde rojo (`2 px`, `color/feedback/error`), sino que incorpora redundancia visual y textual mediante el ícono `Icon/Alert` (`16 × 16 px`) y el mensaje explícito `"Ingrese un DNI de 8 dígitos"` en `color/feedback/error`.

![Componente Maestro Input 5 Estados y Propiedades](img/p3-input-variantes.png)

---

### 3.2 Componente Maestro `Card` (2 Variantes de `Layout` y Propiedades Booleanas)

Se construyó el componente `Card` con fondo `color/bg/surface`, esquinas `radius/lg`, sombra `Elevation/1` y padding `space/16`. El bloque de acciones (`Actions`) reutiliza **instancias anidadas reales** del componente maestro `Button` (`Type=Primary` para `"Elegir"` y `Type=Ghost` para `"Ver perfil"`).

* **Variantes (`Layout`):** `Horizontal` (contenedor de imagen fijo de `64 × 64 px` a la izquierda y contenido a la derecha) y `Vertical` (imagen superior `Fill × 140 px` y contenido apilado debajo).
* **Propiedades booleanas configuradas:** `Show image` (controla la visibilidad del contenedor de imagen/ícono médico) y `Show actions` (controla la visibilidad del contenedor de botones `Actions`).

![Componente Maestro Card 2 Layouts y Propiedades](img/p3-card-variantes.png)

---

### 3.3 Pantalla `Reservar cita` y Auditoría de Tokens (`Selection colors`)

Se ensambló el frame **`Reservar cita`** (`390 × 844 px`, Auto Layout vertical, `padding: space/24`, `gap: space/16`, fondo `color/bg/canvas`) utilizando únicamente instancias vinculadas del sistema, estilos tipográficos y variables semánticas. Al inspeccionar **Selection colors**, se verificó la ausencia total de valores hexadecimales sueltos (`0` colores sin token).

| Elemento (Capa) | Componente / Variante usada | Tokens aplicados (Variables y Estilos) |
| :--- | :--- | :--- |
| **Frame `Reservar cita`** | Frame raíz (`390 × 844 px`, Auto Layout vertical) | Fondo: `color/bg/canvas` · Padding: `space/24` · Gap: `space/16` |
| **`Heading/H1`** | Estilo tipográfico `Heading/H1` (`"Reserva tu cita"`) | Texto: `color/text/primary` · Tipografía: `Heading/H1` (`24/32 px`) |
| **`Input` (Paciente)** | `Input` (`State=Default`, `Show helper=False`, `Show icon=False`) | Fondo caja: `color/bg/surface` · Borde: `color/border/default` · Label: `color/text/primary` (`Body/Small`) · Placeholder: `color/text/muted` (`Body/Base`) · Radio: `radius/md` · Gap: `space/4` |
| **`Input` (DNI)** | `Input` (`State=Error`, `Show helper=True`, `Show icon=False`) | Fondo caja: `color/bg/surface` · Borde, ícono `Icon/Alert` y texto helper: `color/feedback/error` · Texto ingresado: `color/text/primary` · Radio: `radius/md` |
| **`Input` (Fecha)** | `Input` (`State=Default`, `Show helper=False`, `Show icon=True`) | Fondo caja: `color/bg/surface` · Borde: `color/border/default` · Ícono `Icon/Calendar` y placeholder: `color/text/muted` · Radio: `radius/md` |
| **`Card / Horizontal` (Dra. Rojas)** | `Card` (`Layout=Horizontal`, `Show image=True`, `Show actions=True`) + instancias `Button` (`Primary` y `Ghost`) | Fondo tarjeta: `color/bg/surface` · Radio: `radius/lg` · Sombra: `Elevation/1` · Contenedor ícono: `color/bg/subtle` · Ícono y botón Ghost: `color/text/brand` · Botón Primary: `color/bg/primary` y `color/text/on-primary` |
| **`Card / Horizontal` (Dr. Quispe)** | `Card` (`Layout=Horizontal`, `Show image=True`, `Show actions=True`) + instancias `Button` (`Primary` y `Ghost`) | Fondo tarjeta: `color/bg/surface` · Radio: `radius/lg` · Sombra: `Elevation/1` · Contenedor ícono: `color/bg/subtle` · Ícono y botón Ghost: `color/text/brand` · Botón Primary: `color/bg/primary` y `color/text/on-primary` |
| **`Button / Primary` (CTA Final)** | `Button` (`Type=Primary`, `State=Default`, `Show icon=False`, ancho `Fill`) | Fondo: `color/bg/primary` · Texto: `color/text/on-primary` · Radio: `radius/md` · Padding: `space/24` (H) / `space/12` (V) |

![Verificación de Selection Colors en Pantalla Reservar cita](img/p3-selection-colors.png)

---

### 3.4 Prueba de Anidamiento (`Detach instance` vs. Instancia Vinculada)

Para probar cómo se comportan las instancias anidadas, comparé dos casos en la interfaz. En la Card de la Dra. Rojas (Cardiología), al mantener el vínculo con el componente maestro, el botón 'Elegir' (y el botón inferior 'Confirmar reserva de cita médica') actualizaron su geometría automáticamente cuando cambié el radio del maestro. En cambio, en la Card del Dr. Quispe (Pediatría), al haber roto el vínculo (Detach instance), el botón se quedó 'congelado' con el radio anterior e ignoró la actualización global. Esta prueba me confirmó que desacoplar destruye la Single Source of Truth (fuente única de verdad). Esto genera deuda técnica y visual inmediata, porque futuros cambios de marca, tokens o accesibilidad ya no se propagarán, obligándome a corregir manualmente pantalla por pantalla. Una vez documentada la evidencia, restablecí el radio del botón maestro a radius/md y volví a vincular la instancia de la Card del Dr. Quispe para dejar el sistema limpio y sincronizado.

![Prueba de Anidamiento Card Normal vs Desacoplada](img/p3-prueba-anidamiento.png)

---

### 3.5 Decisión de Arquitectura: Variante vs. Propiedad Booleana (`Button` y `Card`)
1. Para decidir cómo manejar la opción de 'con ícono / sin ícono' en el botón, evalué dos caminos y concluí que lo más eficiente es usar una propiedad booleana (Show icon) en lugar de crear una variante separada. Hice el cálculo rápido: si lo manejaba como variante, la matriz se duplicaría (3 tipos × 4 estados × 2 opciones de ícono = 24 variantes). En cambio, usando un booleano, el sistema se mantiene limpio con solo 12 variantes (3 tipos × 4 estados). La justificación es que duplicar las variantes a 24 significaría duplicar el mantenimiento de estilos, bordes y tokens para cada estado (Default, Hover, Focus, Disabled). Como el Auto Layout ya se encarga de absorber o liberar el espacio del ícono automáticamente al ocultarlo, no tiene sentido inflar el componente, es más escalable, más limpio y mucho más fácil de mantener a largo plazo.
2. Cuando solo muestro u oculto un nodo hijo (como el ícono), la estructura del contenedor no cambia: el Auto Layout simplemente absorbe o libera ese espacio. Pero al pasar de horizontal a vertical, lo que cambia es la topología completa del componente: el eje del Auto Layout pasa de fila a columna, la imagen deja de ser un cuadrado fijo de 64 × 64 px para convertirse en un bloque Fill de 140 px, y hasta el flujo de lectura se redistribuye. Un booleano solo sirve para alternar visibilidad (true/false), no para reestructurar el contenedor, por eso, este cambio de arquitectura espacial sí o sí requiere variantes explícitas, donde cada una tiene su propia lógica interna bien definida


---

### 3.6 Auditoría de Accesibilidad con IA y Verificación contra WCAG 2.2 AA

Se entregó la captura de la pantalla `Reservar cita` a un modelo de IA solicitando una auditoría de accesibilidad bajo **WCAG 2.2 AA**, contrastando cada observación con mediciones reales en Figma:

| Observación reportada por la IA | Veredicto técnico | Verificación contra WCAG 2.2 AA y mediciones reales |
| :--- | :--- | :--- |
| **1. "El estado de error del campo DNI cumple con no usar solo color al incluir ícono y mensaje descriptivo."** | **Correcta** | **Cumple WCAG 1.4.1 (*Uso del color*) y 3.3.1 (*Identificación de errores*):** Combina borde rojo (`2 px`, `color/feedback/error`), ícono `Icon/Alert` y mensaje textual específico (`"Ingrese un DNI de 8 dígitos"`). |
| **2. "Los botones principales tienen buen contraste de texto blanco sobre azul médico."** | **Correcta** | **Cumple WCAG 1.4.3 (*Contraste mínimo*):** El par `color/text/on-primary` (`#FFFFFF`) sobre `color/bg/primary` (`#1557B0`) alcanza un ratio de **`6.94:1`**, superando el mínimo de `4.5:1` para texto normal. |
| **3. "El texto placeholder 'Nombres y apellidos' y los horarios 'Lun - Vie...' tienen bajo contraste."** | **Falsa (Falso positivo parcial)** | El token `color/text/muted` (`#595959` sobre `#FFFFFF`) supera el umbral de `7.00:1` en los textos informativos secundarios (horarios y helper), y bajo **WCAG 1.4.3** los textos de marcador de posición (*placeholders*) no activos están exentos mientras exista un `Label` visible con alto contraste (`color/text/primary`, ratio `> 15:1`). |
| **4. "Falta un encabezado semántico `H1` visible que identifique el propósito de la pantalla."** | **Falsa (Alucinación)** | En la parte superior del frame existe explícitamente el encabezado `"Reserva tu cita"` con estilo `Heading/H1` (`24 px` Bold), cumpliendo **WCAG 2.4.6 (*Encabezados y etiquetas*)**. |
| **Problema real NO detectado por la IA: Espaciado vertical y posible desbordamiento en viewport `390 × 844 px` + ausencia de indicador de foco visible (`Focus`) en campos.** | **Hallazgo real omitido** | 1) En pantallas móviles de `844 px` de alto, al desplegarse el teclado virtual sobre los campos `Paciente`, `DNI` o `Fecha`, el botón inferior `"Confirmar reserva de cita médica"` queda oculto sin un contenedor con desplazamiento (*scroll*) definido (**WCAG 1.4.10 *Reflow***). 2) Aunque el estado `Error` indica dónde corregir el DNI, ninguno de los campos muestra un cursor o anillo de foco activo inicial para usuarios de teclado/lectores de pantalla (**WCAG 2.4.7 *Foco visible***), ni los campos obligatorios indican explícitamente su obligatoriedad (`*` o texto `"Obligatorio"` según **WCAG 3.3.2**). |


---

## 4. Pregunta 4: Arquitectura del Sistema (Mermaid), Especificación DTCG 2025.10, Bitácora de IA y Conclusión

### 4.1 Jerarquía del Sistema de Diseño (`Mermaid flowchart LR`)

```mermaid
flowchart LR
    subgraph Primitivos["1. Colecciones Primitivas"]
        P_Color["Primitives<br/>(blue, neutral, red, green)"]
        P_Space["Spacing<br/>(space/4 .. space/48)"]
        P_Radius["Radius<br/>(radius/sm, md, lg)"]
    end

    subgraph Semanticos["2. Tokens Semánticos (Alias)"]
        T_Bg["color/bg/*"]
        T_Text["color/text/*"]
        T_Border["color/border/*"]
        T_Feed["color/feedback/*"]
    end

    subgraph Componentes["3. Biblioteca de Componentes"]
        C_Btn["Button<br/>(12 variantes + Show icon)"]
        C_Input["Input<br/>(5 estados + 5 props)"]
        C_Card["Card<br/>(Horizontal / Vertical)"]
    end

    subgraph Pantalla["4. Pantalla de Producto"]
        S_Cita["Reservar cita<br/>(390 x 844 px · WCAG 2.2 AA)"]
    end

    P_Color -->|alias| T_Bg
    P_Color -->|alias| T_Text
    P_Color -->|alias| T_Border
    P_Color -->|alias| T_Feed

    T_Bg --> C_Btn
    T_Text --> C_Btn
    T_Border --> C_Btn
    P_Space --> C_Btn
    P_Radius --> C_Btn

    T_Bg --> C_Input
    T_Text --> C_Input
    T_Border --> C_Input
    T_Feed --> C_Input
    P_Space --> C_Input
    P_Radius --> C_Input

    T_Bg --> C_Card
    T_Text --> C_Card
    P_Space --> C_Card
    P_Radius --> C_Card

    C_Btn -->|instancia anidada| C_Card

    C_Input --> S_Cita
    C_Card --> S_Cita
    C_Btn --> S_Cita
    T_Bg --> S_Cita
    T_Text --> S_Cita
    P_Space --> S_Cita
```
---

### 4.2 Especificación Oficial Design Tokens Format Module 2025.10 (`designtokens.org`)

| Concepto | Cómo lo define la especificación DTCG 2025.10 | Ejemplo de su archivo (`tokens/tokens.json`) |
| :--- | :--- | :--- |
| **Grupo (*Group*)** | Objeto JSON que agrupa tokens relacionados o subgrupos anidados para estructurar jerárquicamente el sistema. Puede declarar propiedades heredables como `$type` y `$description`. | `"brand": { "$value": "{Primitives.blue.600}", "$description": "..." }` |
| **`$value`** | Propiedad obligatoria en todo token de diseño que almacena su valor concreto (color hexadecimal, objeto de dimensión `{value, unit}`, etc.) o una referencia de alias. | `"$value": "#1557B0"` o `"$value": { "value": 16, "unit": "px" }` |
| **`$type`** | Propiedad que especifica la categoría semántica y estructural del valor del token (`color`, `dimension`, `number`, etc.) para su validación y transformación por herramientas. | `"$type": "color"` o `"$type": "dimension"` |
| **`$description`** | Propiedad opcional de cadena de texto (*string*) para documentar el propósito funcional o las pautas de accesibilidad de un token o grupo. | `"$description": "Fondo de acciones principales (Button Primary)."` |
| **Alias (referencia a otro token)** | Token cuyo `$value` referencia dinámicamente la ruta jerárquica de otro token existente encerrada entre llaves `{grupo.token}`, heredando su valor sin duplicarlo. | `"$value": "{Primitives.blue.600}"` |

---
### 4.3 Bitácora de Uso de IA

| # | Pregunta | IA usada | ¿Qué propuso la IA? | Decisión | ¿Por qué? |
| - | -------- | -------- | ------------------- | :------: | --------- |
| 1 | P1 | Gemini | Propuso usar `neutral/400` (`#94A3B8`) sobre fondo blanco `#FFFFFF` para los horarios secundarios y textos de apoyo. | Rechazó | Se verificó el par `#94A3B8` sobre `#FFFFFF` en **WebAIM Contrast Checker**, obteniendo `2.56:1` (incumple WCAG 2.2 AA). Se sustituyó por `neutral/600` (`#595959`), logrando un ratio real de `7.00:1`. |
| 2 | P1 | Gemini | Sugirió dividir las variables en `Primitives` (valores hexadecimales puros) y `Tokens` semánticos referenciados mediante alias por rol de interfaz. | Aceptó | Se comprobó en el **panel Variables de Figma** y en la **especificación oficial DTCG 2025.10 (`designtokens.org`)** que el aliasing permite mantener una única fuente de verdad sin duplicar valores. |
| 3 | P2 | Gemini | Planteó modelar el ícono opcional de `Button` multiplicando las variantes (`Type × State × Icon` = 24 variantes en el Component Set). | Corrigió | Se verificó en el **panel de propiedades de Figma** que configurar `Show icon` como propiedad booleana mantiene el flujo de Auto Layout y reduce la matriz de `24` a `12` variantes. |
| 4 | P2 | Gemini | Recomendó configurar `Button` con Auto Layout horizontal, `Hug contents`, padding `12 px / 24 px` y altura mínima de `44 px`. | Aceptó | Se comprobó en el **panel de diseño de Figma** (altura computada de `44 px`) y contra **WCAG 2.2 Criterio 2.5.8 (*Target Size Minimum*)**, asegurando área táctil mínima en dispositivos móviles. |
| 5 | P3 | Gemini | Al auditar la captura de `Reservar cita`, afirmó que faltaba un encabezado `H1` visible y que los horarios tenían bajo contraste. | Rechazó | Se inspeccionó el **árbol de capas de Figma**, confirmando la existencia de `Heading/H1` (`"Reserva tu cita"`, `32 px` Bold) y verificando en **WebAIM** que `color/text/muted` (`#595959`) alcanza `7.00:1`. |
| 6 | P3 | Agente Figma + Gemini | Generó la estructura inicial de `Reservar cita`, dejando el fondo del frame raíz (`390 × 844 px`) con valor hexadecimal `#FFFFFF` suelto. | Corrigió | Al revisar **Selection colors en Figma**, se identificó el `#FFFFFF` sin variable y se vinculó al token semántico `color/bg/canvas`, dejando `0` colores sin token. |

---

## 5. Checklist de Verificación del Laboratorio (8 Criterios)

- [x] **1. Colecciones de variables configuradas:** `Primitives`, `Tokens`, `Spacing` y `Radius` creadas en Figma con enlaces semánticos por alias (sin colores hexadecimales sueltos).
- [x] **2. Contraste accesible WCAG 2.2 AA verificado:** Todos los pares texto/fondo y borde/fondo validados en WebAIM Contrast Checker (`≥ 4.5:1` en texto y `≥ 3.0:1` en bordes).
- [x] **3. Escala tipográfica y elevación definidas:** 8 estilos de texto (`Heading/Display` a `Caption`) y estilo de sombra (`Elevation/1`) documentados en `Cover y Fundamentos`.
- [x] **4. Component Set `Button` completo:** 12 variantes (`Type × State`), propiedad booleana `Show icon`, Auto Layout y altura táctil mínima de `44 px` (WCAG 2.5.8).
- [x] **5. Component Sets `Input` y `Card` completos:** `Input` con 5 estados (`Error` accesible según WCAG 1.4.1) y 5 propiedades; `Card` con 2 layouts (`Horizontal`, `Vertical`), booleanos y botones anidados como instancias reales.
- [x] **6. Pantalla `Reservar cita` y prueba de anidamiento validadas:** Pantalla móvil `390 × 844 px` auditada con `Selection colors` (0 HEX sueltos) y prueba comparativa `Detach instance` documentada.
- [x] **7. Exportación DTCG 2025.10 válida:** Archivo [`tokens/tokens.json`](tokens/tokens.json) estructurado conforme a `designtokens.org` (2025.10) preservando referencias `{alias}`.
- [x] **8. Documentación y repositorio GitHub completos:** Páginas `Cover y Fundamentos` (con miniatura activa) y `Componentes` documentadas en Figma, `README.md` con badges, tabla de contenidos, capturas, diagrama Mermaid, bitácora de IA (6 entradas), checklist (8 criterios) y conclusión (+150 palabras), respaldado por ≥ 6 commits progresivos.

---

## 6. Conclusión

Durante la construcción de DS-SaludTec, tomé todas las decisiones estructurales con criterio técnico propio, validando empíricamente cada paso más allá de lo que me sugería la IA. En la capa de fundamentos, decidí separar estrictamente los valores crudos (Primitives) de los roles funcionales (Tokens con alias), lo que me garantiza escalabilidad y mantenimiento centralizado. También ajusté los tonos neutros y de estado después de comprobar los ratios reales en WebAIM Contrast Checker, no por intuición. En la arquitectura de componentes, opté por configurar los contenedores internos con Hug contents y los controles de formulario con Fill container dentro del lienzo móvil de 390 px, evitando así cualquier desbordamiento horizontal. Para el Button y la Card, decidí modelar Show icon y Show image / Show actions como propiedades booleanas, evitando la explosión combinatoria de variantes. Las variantes las reservé únicamente para cambios estructurales reales, como el Layout (Horizontal vs. Vertical), además, mantuve todas las instancias anidadas sin desacoplarlas y me aseguré de que el estado Error del Input comunicara la falla con ícono y texto explícito, cumpliendo con WCAG 1.4.1. Al auditar las respuestas de la IA, detecté varios errores concretos: me propuso un gris con contraste insuficiente (2.56:1), sugirió duplicar innecesariamente las variantes del Button a 24, alucinó que faltaba el encabezado H1 en una revisión visual, y dejó un color hexadecimal sin vincular al generar la pantalla. Todos estos fallos los corregí contrastando contra WebAIM, el panel Selection colors de Figma y la especificación oficial DTCG 2025.10. En resumen, la IA me sirvió muchísimo para acelerar la estructuración de tablas comparativas, generar prompts de ensamblaje y transformar el JSON exportado al esquema DTCG 2025.10. Pero quedó clarísimo que no es confiable para validar contrastes reales, geometría computada ni auditorías visuales sin verificación humana directa en Figma.