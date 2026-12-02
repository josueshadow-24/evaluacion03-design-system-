# DS-SaludTec — Sistema de Diseño 

Sistema de diseño accesible (WCAG 2.2 AA) y escalable construido en Figma con Design Tokens (DTCG 2025.10) y componentes atómicos para la aplicación de reserva de citas médicas SaludTec.

## Pregunta 1: Fundamentos visuales – Paleta de color y design tokens

### 1.1 Inventario de interfaz y propuesta de unificación

| Categoría | Valores encontrados | N.° de variantes | Valor propuesto para el sistema |
| :--- | :--- | :---: | :--- |
| **Azules de marca / enlaces** | `#2B7BD6` (Reservar), `#1A73E8` (Confirmar), `#3D8BFD` (Enlaces) | 3 | `#1557B0` (`brand/600` primario accesible) y `#1E6AD4` (`brand/500` enlaces/hover) |
| **Colores de estado** | `#E53935` (Cancelar / Error), `#43A047` (Disponible / Éxito) | 2 | `#C62828` (`red/700` error accesible) y `#2E7D32` (`green/800` éxito accesible) |
| **Grises de texto** | `#222222`, `#1A1A1A`, `#333333` (Títulos), `#9E9E9E` (Texto de ayuda) | 4 | `#1A1A1A` (`neutral/900` títulos/cuerpo) y `#595959` (`neutral/600` texto secundario/ayuda) |
| **Bordes de inputs** | `#D9D9D9`, `#CCCCCC` (sobre `#FFFFFF`) | 2 | `#757575` (`neutral/500` borde por defecto ≥ 3:1) y `#1557B0` (foco) |
| **Tamaños de texto** | `13 · 14 · 15 · 17 · 18 · 22 · 26 · 30 px` | 8 | Escala modular base 16 px (razón 1.25): `12, 14, 16, 20, 24, 32, 40 px` |
| **Radios de borde** | `4 px`, `6 px`, `8 px`, `12 px` | 4 | `4 px` (`radius/sm`), `8 px` (`radius/md`) y `12 px` (`radius/lg`) |

> **Conclusión del inventario:** El sistema debe eliminar la fragmentación de 3 azules de marca sin jerarquía, 4 grises de texto con bajo contraste y 8 tamaños tipográficos arbitrarios que obligan a los desarrolladores a adivinar valores. Al unificar estos estilos en tokens semánticos y escalas estandarizadas, se garantiza consistencia visual, accesibilidad WCAG 2.2 AA y mantenimiento centralizado en toda la aplicación SaludTec.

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

Al modificar el primitivo `blue/600` de `#1557B0` a `#0F766E`, todas las capas vinculadas a `color/bg/primary` en `Cover y Fundamentos` se actualizaron automáticamente sin editar componentes individuales. Verificado en WebAIM (`#FFFFFF` sobre `#0F766E`), el contraste obtenido fue de **5.47 : 1** (`Pass` bajo WCAG 1.4.3 ≥ 4.5:1), por lo que cumple accesibilidad antes de restablecer el valor institucional original `#1557B0` (`6.94 : 1`).

![Prueba de Escalabilidad Antes](img/p1-escalabilidad-antes.png)
![Prueba de Escalabilidad Después](img/p1-escalabilidad-despues.png)


## Pregunta 2: Tipografía, Espaciado y Componente Button

### 2.1 Escala Modular Tipográfica y Mapeo de Tamaños

Fórmula de escala modular con base $16\text{ px}$ y razón $r = 1.25$ (*Major Third*): $\text{Tamaño}(n) = 16 \times 1.25^n$

* **$n = -2$ (`Caption`):** $16 \times 1.25^{-2} = 10.24\text{ px} \rightarrow \mathbf{12\text{ px}}$ *(mínimo legible en móvil)*
* **$n = -1$ (`Body/Small`):** $16 \times 1.25^{-1} = 12.80\text{ px} \rightarrow \mathbf{14\text{ px}}$
* **$n = 0$ (`Body/Base`):** $16 \times 1.25^{0} = \mathbf{16\text{ px}}$
* **$n = 1$ (`Heading/H4`):** $16 \times 1.25^{1} = \mathbf{20\text{ px}}$
* **$n = 2$ (`Heading/H3`):** $16 \times 1.25^{2} = 25.00\text{ px} \rightarrow \mathbf{24\text{ px}}$
* **$n = 3$ (`Heading/H2`):** $16 \times 1.25^{3} = 31.25\text{ px} \rightarrow \mathbf{32\text{ px}}$
* **$n = 4$ (`Heading/Display`):** $16 \times 1.25^{4} = 39.06\text{ px} \rightarrow \mathbf{40\text{ px}}$

> **Justificación del redondeo:** Las interfaces digitales operan sobre una retícula espacial de 4 puntos. Los valores decimales (`31.25 px` o `39.06 px`) provocan renderizado subpíxel borroso en distintas densidades de pantalla y desalinean el ritmo vertical. Al ajustar los tamaños de fuente a `20, 24, 32, 40 px` y los interlineados  a múltiplos exactos de `4 px` (`16, 20, 24, 28, 32, 40, 48 px`), cada bloque de texto encaja con precisión matemática dentro de los componentes con *Auto Layout*.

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

Al reemplazar la etiqueta corta `"Reservar"` por el texto extenso **`"Confirmar reserva de cita médica"`**, se evidenció el comportamiento estructural de ambos enfoques:

* **Diferencia entre `Fixed` y `Hug contents`:**
  * **`Fixed` (Ancho fijo — botón heredado de `180 × 36 px` sin Auto Layout):** El contenedor mantiene una dimensión rígida predefinida (`180 px`) sin importar el tamaño de su contenido interno. Al insertar un texto largo, la etiqueta desborda los límites visuales del botón o se recorta, obligando a redimensionar manualmente cada instancia pantalla por pantalla.
  * **`Hug contents` (Abrazar contenido — nuevo componente `Button` con Auto Layout):** El contenedor calcula dinámicamente su ancho a partir del tamaño real de sus elementos hijos (ícono `16 × 16 px` + `gap: space/8` + texto `Label`) y suma automáticamente los márgenes internos vinculados (`padding horizontal: space/24` = `24 px` por lado), expandiéndose de forma fluida sin recortes.
* **Cumplimiento de tamaño mínimo de objetivo (WCAG 2.2 AA — Criterio 2.5.8 *Target Size Minimum*):**
  * El estándar **WCAG 2.2 AA (2.5.8)** exige un área mínima de objetivo interactivo de **`24 × 24 px`**.
  * Nuestro componente `Button` posee una altura fija de **`44 px`** y un ancho dinámico superior a `140 px` (alcanzando `~290 px` con `"Confirmar reserva de cita médica"`), superando holgadamente tanto el mínimo obligatorio de **`24 × 24 px`** de WCAG 2.5.8 como la recomendación ergonómica táctil de **`44 × 44 px`** para interfaces móviles de salud.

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