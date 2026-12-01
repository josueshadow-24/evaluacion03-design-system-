# DS-SaludTec — Sistema de Diseño 

Sistema de diseño accesible (WCAG 2.2 AA) y escalable construido en Figma con Design Tokens (DTCG 2025.10) y componentes atómicos para la aplicación de reserva de citas médicas SaludTec.

## Pregunta 1: Fundamentos Visuales – Paleta de Color y Design Tokens

### 1.1 Inventario de Interfaz y Propuesta de Unificación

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

Los componentes del sistema de diseño deben vincularse exclusivamente a tokens semánticos (como `color/bg/primary`) y nunca a tokens primitivos (`blue/700`) ni a códigos hexadecimales crudos (`#1557B0`), porque el token semántico desacopla la **intención funcional** del componente respecto a su **representación visual** específica:

* **Cambio de color corporativo de marca:** Si SaludTec cambia su identidad de azul institucional a verde clínico (`#0F766E`), basta con actualizar una única referencia en la colección `Tokens` hacia el primitivo correspondiente para que todos los botones primarios, enlaces y estados activos se actualicen automáticamente. Con `blue/700`, el nombre perdería coherencia semántica y requeriría reasignar capas; con hexadecimales directos, obligaría a editar manualmente cada pantalla, generando inconsistencias y deuda técnica.
* **Implementación de modo Dark:** Los tokens semánticos permiten agregar una segunda columna de modo (`Light` / `Dark`) en la colección `Tokens` (por ejemplo, cambiando `color/bg/surface` de `neutral/0` a `neutral/900`) sin modificar ningún componente. Usar primitivos o hexadecimales crudos impediría el cambio dinámico de tema y rompería el contraste en modo oscuro.

---

### 1.5 Prueba de Escalabilidad

Al modificar el primitivo `blue/600` de `#1557B0` a `#0F766E`, todas las capas vinculadas a `color/bg/primary` en `Cover y Fundamentos` se actualizaron automáticamente sin editar componentes individuales. Verificado en WebAIM (`#FFFFFF` sobre `#0F766E`), el contraste obtenido fue de **5.47 : 1** (`Pass` bajo WCAG 1.4.3 ≥ 4.5:1), por lo que cumple accesibilidad antes de restablecer el valor institucional original `#1557B0` (`6.94 : 1`).

![Prueba de Escalabilidad Antes](img/p1-escalabilidad-antes.png)
![Prueba de Escalabilidad Después](img/p1-escalabilidad-despues.png)