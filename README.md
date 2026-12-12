# Modulo1MasterTarea1# [Nombre del proyecto]
## Portada

| Campo | Información |
|---|---|
| **Nombre del proyecto** | [Escriba el nombre del proyecto] |
| **Asignatura / Módulo** | [Escriba la asignatura o módulo] |
| **Tarea / Actividad** | [Escriba el número y nombre de la tarea] |
| **Autor(a)** | [Nombre completo] |
| **Institución** | [Nombre de la institución] |
| **Fecha de entrega** | [DD/MM/AAAA] |
| **Versión del documento** | [0.0.1] |

---

## Índice

1. [Introducción](#1-introducción)
2. [Información general del proyecto](#2-información-general-del-proyecto)
3. [Estructura del proyecto](#3-estructura-del-proyecto)
4. [Requisitos y entorno de ejecución](#4-requisitos-y-entorno-de-ejecución)
5. [Instalación y puesta en marcha](#5-instalación-y-puesta-en-marcha)
6. [Descripción de las páginas y secciones](#6-descripción-de-las-páginas-y-secciones)
7. [Diseño y estilos (CSS3)](#7-diseño-y-estilos-css3)
8. [Funcionalidad e interactividad (JavaScript)](#8-funcionalidad-e-interactividad-javascript)
9. [Estructura y semántica (HTML5)](#9-estructura-y-semántica-html5)
10. [Accesibilidad y compatibilidad](#10-accesibilidad-y-compatibilidad)
11. [Pruebas realizadas](#11-pruebas-realizadas)
12. [Problemas conocidos y limitaciones](#12-problemas-conocidos-y-limitaciones)
13. [Recomendaciones](#13-recomendaciones)
14. [Conclusiones](#14-conclusiones)
15. [Declaración de uso de Inteligencia Artificial](#15-declaración-de-uso-de-inteligencia-artificial)
16. [Referencias](#16-referencias)
17. [Anexos](#17-anexos)

---

## 1. Introducción

### 1.1 Propósito del documento
*Explique para qué se escribe este documento y quién es su público (docente, equipo, usuarios finales).*

[Texto]

### 1.2 Descripción general del proyecto
*Resuma en un párrafo qué es el sitio web, qué problema resuelve o qué muestra.*

[Texto]

### 1.3 Objetivos
**Objetivo general:**

[Texto]

**Objetivos específicos:**

- [Objetivo específico 1]
- [Objetivo específico 2]
- [Objetivo específico 3]

### 1.4 Alcance
*Indique qué incluye el proyecto y qué queda fuera de él.*

- **Incluye:** [Texto]
- **No incluye:** [Texto]

---

## 2. Información general del proyecto

| Campo | Descripción |
|---|---|
| **Tipo de proyecto** | [Sitio web estático / Landing page / Portafolio / Otro] |
| **Lenguajes** | HTML5, CSS3, JavaScript |
| **Librerías o frameworks externos** | [Ninguno / Listar] |
| **Fuentes tipográficas** | [Origen: Google Fonts, locales, etc.] |
| **Repositorio** | [URL o "No aplica"] |
| **Sitio publicado** | [URL o "No publicado"] |
| **Licencia** | [Tipo de licencia o "No aplica"] |
| **Estado actual** | [En desarrollo / Finalizado / En mantenimiento] |

---

## 3. Estructura del proyecto

*Muestre el árbol de carpetas y archivos y describa la función de cada uno.*

```text
Modulo1MasterTarea1/
├── index.html                  # Página principal "El arte de Imaginar"
├── README.md                   # Documentación del proyecto
├── .gitignore                  # Archivos ignorados por Git
├── css/
│   ├── style.css               # Hoja de estilos principal (vacía por ahora)
│   └── test.css                # Estilos de la barra de donativos
├── pages/
│   ├── artists-pages.html      # Página de artistas
│   ├── gallery-page.html       # Página de exposición online
│   ├── model-page.html         # Página modelo
│   ├── contact-page.html       # Página de contacto
│   ├── faq-pages.html          # Página de preguntas frecuentes
│   └── infoBarra.txt           # Fragmento HTML de la barra de progreso de donativos
├── media/
│   ├── Mariposa naranja entre orquídeas y rocas.png
│   ├── composition_ver1.png
│   ├── imgen_composition.png
│   ├── Muestrario de colores.png
│   └── estructura de referencia/   # Material de referencia
└── scripts/                    # Carpeta vacía (reservada para JavaScript)
```

| Archivo / Carpeta | Función |
|---|---|
| index.html | Página principal con la portada, el progreso de donativos, la galería, los artistas, los niveles de donativo y el manifiesto. |
| css/style.css | Hoja de estilos principal. Actualmente vacía. |
| css/test.css | Estilos de la tarjeta de donativos: contenedor, texto de recaudado/meta, barra de progreso y porcentaje. |
| pages/*.html | Páginas secundarias con la misma estructura base (nav, título y footer). Enlazan a `../index.html` y a las demás páginas. |
| pages/infoBarra.txt | Fragmento HTML de la barra de progreso de donativos (5.000 € de 10.000 €, 50 %), para copiar en las páginas. |
| media/ | Recursos gráficos del proyecto. |
| scripts/ | Carpeta reservada para JavaScript. Actualmente vacía. |

### 3.1 Registro de cambios

**Versión de la documentación:** commit `5c1cd05` en la rama `docs/plantilla-documentacion`.

| Cambio | Detalle |
|---|---|
| Actualización | `index.html` pasó de plantilla vacía a una estructura con secciones de navegación, portada, progreso de donativos, galería, artistas, niveles de donativo, manifiesto y pie de página. Muchos campos aún tienen texto de marcador. |
| Nuevo | `css/style.css` (vacío) y `css/test.css` con los estilos de la barra de donativos. |
| Nuevo | `pages/` con cinco páginas secundarias (artistas, galería, modelo, contacto y FAQ) y el fragmento `infoBarra.txt`. |
| Nuevo | Imágenes en `media/`: la mariposa naranja y `composition_ver1.png`. |

**Pendientes detectados:**

- `css/style.css` no tiene reglas. Los estilos de `index.html` y de las páginas no se aplican todavía.
- `index.html` y las páginas tienen `src` y `href` vacíos, y textos de marcador (`nombre`, `value`, `title of picture`, `Heading`).
- El `<h3>` de "ACTUAL / de META" en `index.html` está anidado de forma incorrecta (un `<h3>` dentro de otro).
- Los campos `mecenas` y `aria-valuemax="12000"` en la barra de progreso de `index.html` necesitan revisión.
- Las páginas de `pages/` tienen un `<h1>` de marcador en inglés ("Artists Page", "Gallery Page", etc.) y comentarios de plantilla, que conviene limpiar. `model-page.html` no tiene `<h1>`.
- Todas las páginas usan el mismo `<title>` "El arte de Imaginar". Conviene darles títulos propios.
- `css/test.css` no está enlazado desde ninguna página todavía.

---

## 4. Requisitos y entorno de ejecución

**Navegadores compatibles probados:**

- [Chrome, versión ___]
- [Firefox, versión ___]
- [Safari, versión ___]
- [Edge, versión ___]

**Software necesario:** [Editor de código, extensión de navegador, servidor local, etc. o "Ninguno: basta con abrir index.html"]

---

## 5. Instalación y puesta en marcha

*Describa los pasos exactos para que alguien más pueda ejecutar el sitio.*

1. [Paso 1: obtener el proyecto]
2. [Paso 2: abrir la carpeta]
3. [Paso 3: abrir `index.html` en el navegador o usar un servidor local]

---

## 6. Descripción de las páginas y secciones

| Página / Sección | Propósito | Contenido principal | Elementos interactivos |
|---|---|---|---|
| [Inicio] | [Texto] | [Texto] | [Texto] |
| [Sección 2] | [Texto] | [Texto] | [Texto] |

*Incluya una captura de pantalla por cada página en el Anexo A.*

---

## 7. Diseño y estilos (CSS3)

### 7.1 Paleta de colores

| Uso | Nombre | Código HEX |
|---|---|---|
| Color primario | [Nombre] | [#000000] |
| Color secundario | [Nombre] | [#000000] |
| Color de acento | [Nombre] | [#000000] |
| Fondo | [Nombre] | [#000000] |
| Texto | [Nombre] | [#000000] |

### 7.2 Tipografía

| Elemento | Fuente | Tamaño | Peso |
|---|---|---|---|
| Títulos (h1–h3) | [Fuente] | [valor] | [valor] |
| Texto de párrafo | [Fuente] | [valor] | [valor] |

### 7.3 Diseño responsivo

| Punto de quiebre | Ancho | Cambios aplicados |
|---|---|---|
| Móvil | [< 600px] | [Texto] |
| Tablet | [600px – 1024px] | [Texto] |
| Escritorio | [> 1024px] | [Texto] |

**Técnicas utilizadas:** [Flexbox / Grid / Media queries / Unidades relativas / Otras]

---

## 8. Funcionalidad e interactividad (JavaScript)

*Documente cada funcionalidad. Una tabla por archivo JavaScript suele bastar.*

| Función / Evento | Archivo | Descripción | Disparador (evento) |
|---|---|---|---|
| [nombreFuncion()] | [js/script.js] | [Qué hace] | [click, submit, scroll, etc.] |

**Librerías o APIs del navegador empleadas:** [DOM, localStorage, Fetch, etc.]

---

## 9. Estructura y semántica (HTML5)

- **Etiquetas semánticas utilizadas:** [header, nav, main, section, article, footer, etc.]
- **Formularios (si aplica):** [Campos, validaciones y tipos de entrada]
- **Metadatos:** [charset, viewport, description, etc.]

---

## 10. Accesibilidad y compatibilidad

| Criterio | ¿Cumple? (Sí / No / Parcial) | Observaciones |
| Textos alternativos en imágenes | [ ] | [Texto] |
| Contraste de color suficiente | [ ] | [Texto] |
| Navegación con teclado | [ ] | [Texto] |
| Etiquetas en formularios | [ ] | [Texto] |
| Diseño responsivo | [ ] | [Texto] |
| Validación HTML y CSS | [ ] | [Texto] |

---

## 11. Pruebas realizadas

| Tipo de prueba | Descripción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| Visual en escritorio | [Texto] | [Texto] | [Texto] | [Aprobado / Fallido] |
| Visual en móvil | [Texto] | [Texto] | [Texto] | [Aprobado / Fallido] |
| Funcional (JavaScript) | [Texto] | [Texto] | [Texto] | [Aprobado / Fallido] |
| Enlaces | [Texto] | [Texto] | [Texto] | [Aprobado / Fallido] |
| Validación de código | [Texto] | [Texto] | [Texto] | [Aprobado / Fallido] |

---

## 12. Problemas conocidos y limitaciones

| # | Descripción | Impacto (Alto / Medio / Bajo) | Solución propuesta |
|---|---|---|---|
| 1 | [Texto] | [Texto] | [Texto] |

---

## 13. Recomendaciones

*Proponga mejoras concretas, priorizadas y justificadas.*

| # | Recomendación | Motivo | Prioridad (Alta / Media / Baja) |
|---|---|---|---|
| 1 | [Texto] | [Texto] | [Texto] |
| 2 | [Texto] | [Texto] | [Texto] |

---

## 14. Conclusiones

*Redacte una conclusión por cada objetivo específico y una conclusión general.*

**Sobre los objetivos alcanzados:**

- [Conclusión 1]
- [Conclusión 2]

**Sobre los aprendizajes obtenidos:**

- [Texto]

**Conclusión general:**

[Texto]

---

## 15. Declaración de uso de Inteligencia Artificial

*Complete esta sección con honestidad. Indique todas las herramientas de IA utilizadas, incluso si solo sirvieron para consultas o correcciones menores.*

### 15.1 Uso de herramientas de IA

| Herramienta de IA | Versión / Modelo | Fecha de uso | Finalidad |
|---|---|---|---|
| [Nombre de la herramienta] | [Versión] | [DD/MM/AAAA] | [Ej.: generar código base, revisar sintaxis, redactar textos, traducir] |

### 15.2 Partes del proyecto con apoyo de IA

| Parte del proyecto | Archivo(s) | Tipo de apoyo (Generación / Sugerencia / Corrección / Revisión) |
|---|---|---|
| [Ej.: estructura HTML de la página de inicio] | [index.html] | [Texto] |
| [Ej.: función de validación] | [js/script.js] | [Texto] |

### 15.3 Nivel de intervención humana

- **Porcentaje aproximado de código generado por IA y revisado/modificado por el autor:** [__ %]
- **Descripción de las modificaciones realizadas por el autor:** [Texto]
- **Verificación realizada sobre el contenido generado:** [Pruebas, lectura del código, comprobación de fuentes, etc.]

### 15.4 Textos y contenidos

- **Textos redactados con apoyo de IA:** [Sí / No. Si es Sí, indique cuáles]
- **Imágenes o recursos gráficos generados con IA:** [Sí / No. Si es Sí, indique cuáles y su herramienta]
- **Recursos de terceros utilizados (librerías, fuentes, imágenes):** [Listar con su licencia]

### 15.5 Declaración del autor

> Yo, [Nombre completo], declaro que la información contenida en esta sección es verdadera y que comprendo que soy responsable del contenido final entregado, incluido el que haya sido generado o sugerido por herramientas de inteligencia artificial.

**Firma:** ______________________________  **Fecha:** [DD/MM/AAAA]

---

## 16. Referencias

*Liste las fuentes consultadas en formato APA, IEEE o el que indique su institución.*

1. [Autor. (Año). Título. Editorial o sitio web. URL]
2. [Autor. (Año). Título. Editorial o sitio web. URL]

---

## 17. Anexos

- **Anexo A:** Capturas de pantalla de cada página
- **Anexo B:** Fragmentos de código relevantes
- **Anexo C:** Resultados de validación (W3C HTML y CSS, consola del navegador)
- **Anexo D:** [Otros documentos o evidencias]
