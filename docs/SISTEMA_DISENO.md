# Sistema de diseño — Portfolio Data & BI

- **Autor:** Steven Torres
- **Versión:** 1.0.0
- **Fecha:** 7 de diciembre de 2026
- **Estado:** Validado visual y funcionalmente

---

## 1. Objetivo

Establecer un sistema de diseño modular, consistente, escalable y reutilizable para el portafolio profesional orientado al análisis de datos y Business Intelligence.

El sistema busca garantizar:

- Consistencia visual entre páginas.
- Separación de responsabilidades.
- Facilidad de mantenimiento.
- Reutilización de componentes.
- Adaptabilidad a diferentes dispositivos.
- Accesibilidad.
- Escalabilidad del proyecto.

## 2. Identidad visual

Se establece una identidad visual oscura de carácter tecnológico, profesional y minimalista, inspirada en interfaces de análisis de datos y Business Intelligence.

### 2.1. Paleta cromática

| Variable | Color | Propósito |
|---|---|---|
| `--color-bg` | #0B1220 | Fondo principal |
| `--color-surface` | #142033 | Superficies y tarjetas |
| `--color-accent` | #14D4FF | Acentos e interacción |
| `--color-secondary` | #243664 | Elementos secundarios |
| `--color-text` | #CBD5E1 | Texto general |
| `--color-heading` | #F1F5F9 | Encabezados |
| `--color-border` | #4198AB | Bordes y divisiones |

Los colores se centralizan mediante variables CSS para facilitar modificaciones globales sin alterar individualmente los componentes.

## 3. Sistema tipográfico

### 3.1. Familias tipográficas

| Tipografía | Aplicación |
|---|---|
| Space Grotesk | Títulos, encabezados e indicadores |
| Inter | Párrafos, navegación, botones y contenido general |

### 3.2. Escala tipográfica

| Elemento | Tamaño base |
|---|---:|
| H1 | 3 rem |
| H2 | 2 rem |
| H3 | 1.5 rem |
| H4 | 1.25 rem |
| Texto general | 1 rem |
| Texto pequeño | 0.875 rem |
| Texto auxiliar | 0.75 rem |

Los tamaños pueden adaptarse según la resolución del dispositivo.

### 3.3. Pesos tipográficos

- Regular: 400.
- Medium: 500.
- Semibold: 600.
- Bold: 700.

### 3.4. Legibilidad

- Altura de línea compacta: 1.2.
- Altura de línea normal: 1.5.
- Altura de línea ampliada: 1.7.
- Párrafos justificados en escritorio y tablet.
- Párrafos alineados a la izquierda en dispositivos móviles.
- Sin separación silábica automática.
- Idioma del documento: español de Colombia (`es-CO`).

## 4. Sistema de espaciados

Se establece una escala centralizada de espaciados basada en unidades relativas `rem`.

| Variable | rem | Equivalencia |
|---|---:|---:|
| `--space-1` | 0.25 | 4 px |
| `--space-2` | 0.50 | 8 px |
| `--space-3` | 0.75 | 12 px |
| `--space-4` | 1.00 | 16 px |
| `--space-5` | 1.50 | 24 px |
| `--space-6` | 2.00 | 32 px |
| `--space-7` | 3.00 | 48 px |
| `--space-8` | 4.00 | 64 px |
| `--space-9` | 5.00 | 80 px |
| `--space-10` | 6.00 | 96 px |

Las equivalencias en píxeles consideran un tamaño raíz de 16 px.

## 5. Dimensiones estructurales

| Elemento | Dimensión |
|---|---:|
| Contenedor principal | 1200 px máximo |
| Contenedor documental | 720 px máximo |
| Altura mínima de navegación | 72 px |
| Altura mínima de botones | 48 px |
| Margen horizontal móvil | 16 px |
| Margen horizontal tablet | 24 px |
| Margen horizontal escritorio | 32 px |
| Espaciado base entre secciones | 80 px |

## 6. Bordes, sombras y efectos visuales

### 6.1. Radios de borde

| Variable | Valor |
|---|---:|
| `--radius-sm` | 4 px |
| `--radius-md` | 8 px |
| `--radius-lg` | 12 px |
| `--radius-xl` | 20 px |
| `--radius-full` | 9999 px |

### 6.2. Bordes

- Bordes convencionales: 1 px.
- Bordes destacados: 2 px.
- Colores administrados mediante variables globales.

### 6.3. Sombras

Se establecen tres niveles de profundidad visual:

- `--shadow-sm`
- `--shadow-md`
- `--shadow-lg`

### 6.4. Efectos neón

Se definen dos intensidades:

- `--glow-soft`: iluminación ambiental suave.
- `--glow-strong`: iluminación destacada durante la interacción.

Los efectos neón se utilizan de forma controlada, evitando saturación visual y pérdida de legibilidad.

## 7. Estados interactivos

Los componentes interactivos utilizan estados visuales consistentes.

### 7.1. Botones primarios

| Estado | Fondo | Texto |
|---|---|---|
| Normal | Acento | Oscuro |
| Hover | Oscuro | Acento |
| Active | Secundario | Encabezado |
| Disabled | Superficie | Deshabilitado |

### 7.2. Botones secundarios

| Estado | Fondo | Texto |
|---|---|---|
| Normal | Oscuro | Acento |
| Hover | Acento | Oscuro |
| Active | Secundario | Encabezado |
| Disabled | Superficie | Deshabilitado |

La inversión de colores entre los estados normal y hover constituye un principio de interacción del sistema de diseño.

### 7.3. Transiciones

| Velocidad | Duración |
|---|---:|
| Rápida | 150 ms |
| Normal | 250 ms |
| Lenta | 400 ms |

Se contempla la preferencia del usuario por movimiento reducido mediante `prefers-reduced-motion`.

## 8. Arquitectura CSS modular

El sistema de estilos se organiza mediante módulos independientes, aplicando el principio de separación de responsabilidades.

| Archivo | Responsabilidad |
|---|---|
| `style.css` | Punto de entrada e importación de módulos |
| `variables.css` | Variables globales y fuentes |
| `base.css` | Normalización y estilos generales |
| `layout.css` | Distribución y estructura |
| `components.css` | Componentes reutilizables |
| `responsive.css` | Adaptación a dispositivos |

### 8.1. Orden de importación

1. `variables.css`
2. `base.css`
3. `layout.css`
4. `components.css`
5. `responsive.css`

Las páginas HTML únicamente necesitan referenciar el archivo `style.css`.

### 8.2. Principios de mantenimiento

- Centralizar valores reutilizables.
- Evitar estilos en línea.
- Evitar duplicación de reglas.
- Mantener selectores descriptivos.
- Separar estructura, apariencia y comportamiento responsive.
- Priorizar componentes reutilizables.

## 9. Metodología BEM

Se utiliza la metodología Block, Element, Modifier para organizar las clases CSS.

### Bloque

`presentacion`

### Elementos

- `presentacion__contenido`
- `presentacion__imagen`
- `presentacion__enlaces`

### Modificador

`presentacion--documental`

Los modificadores permiten adaptar el comportamiento de un componente sin duplicar su estructura base.

## 10. Diseño responsive

El sistema adopta una estrategia Desktop First.

| Breakpoint | Adaptación |
|---|---|
| 1199 px | Ajuste de márgenes y espaciados |
| 991 px | Reorganización de la presentación |
| 767 px | Adaptación a dispositivos móviles |
| 479 px | Adaptación a pantallas pequeñas |

Se contempla la diferenciación entre dispositivos con interacción mediante cursor y dispositivos táctiles utilizando la característica `hover`.

## 11. Distribución de páginas

### Inicio

- Presentación profesional.
- Fotografía principal.
- Propuesta de valor.
- Enlaces profesionales.

### Sobre mí

- Distribución documental.
- Contenido centrado.
- Ancho de lectura controlado.
- Sin repetición de la fotografía principal.

### Currículum

- Distribución documental.
- Sin fotografía repetida.
- Estructura preparada para incorporar información profesional.

La composición definitiva de estas páginas se desarrollará en fases posteriores.

## 12. Accesibilidad

Se incorporan las siguientes prácticas:

- Uso de HTML semántico.
- Indicadores visuales de foco.
- Navegación mediante teclado.
- Textos alternativos en imágenes.
- Alturas mínimas de elementos interactivos.
- Adaptación tipográfica.
- Compatibilidad con preferencias de movimiento reducido.
- Identificación del idioma del documento.

Estas medidas constituyen una base de accesibilidad y no representan una certificación de cumplimiento WCAG.

## 13. Validación visual y funcional

| Prueba | Resultado |
|---|---|
| Distribución de Inicio | Satisfactorio |
| Distribución de Sobre mí | Satisfactorio |
| Justificación de párrafos en escritorio | Satisfactorio |
| Alineación de párrafos en móvil | Satisfactorio |
| Distribución de Currículum | Satisfactorio |
| Navegación entre páginas | Satisfactorio |
| Posicionamiento del footer | Satisfactorio |
| Ausencia de desplazamiento horizontal | Satisfactorio |
| Inversión de colores en hover | Satisfactorio |
| Adaptación de fotografía principal | Satisfactorio |

Las comprobaciones fueron realizadas manualmente durante el desarrollo.

## 14. Control de versiones

El sistema de diseño se desarrolla bajo Git, utilizando ramas independientes para implementar y validar cambios antes de integrarlos en la rama principal.

Rama de desarrollo:

`feature/sistema-diseño`

## 15. Evolución futura

El sistema constituye la base visual y estructural para las siguientes fases:

- Componentes reutilizables.
- Rediseño de la página de inicio.
- Perfil profesional.
- Portafolio de proyectos.
- Competencias técnicas.
- Currículum y contacto.
- Optimización de accesibilidad.
- SEO y publicación.

Cualquier modificación futura de la identidad visual deberá considerar los principios establecidos en este documento.

---

**Portfolio Data & BI — Steven Torres**