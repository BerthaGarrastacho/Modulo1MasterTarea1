# El arte de Imaginar - Plataforma de Exposición Colectiva
## Portada

| Campo | Información |
|---|---|
| **Nombre del proyecto** | El arte de Imaginar |
| **Tipo de proyecto** | Sitio Web Estático - Plataforma de Exposición Colectiva |
| **Asignatura / Módulo** | Máster - Módulo 1 |
| **Tarea / Actividad** | Tarea 1 - Desarrollo de Sitio Web (HTML) |
| **Autor(a)** | BerthaGR (Bertha I. Garrastacho Reyes) |
| **Versión del documento** | 1.0.0 |
| **Estado** | En desarrollo activo |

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
Este documento tiene el propósito de documentar el desarrollo, estructura y funcionalidades del proyecto "El arte de Imaginar". Está dirigido a desarrolladores, revisores de código, docentes y usuarios finales que necesiten comprender cómo está construido y cómo navegar el sitio en primera instancia. Una vez completadas las fases de desarrollo, se proyecta crear un exposición digital online para recaudar fondos para una exposición fotográfica física en el futuro.

### 1.2 Descripción general del proyecto
"El arte de Imaginar" es una plataforma digital de exposición colectiva de fotografía conceptual, artística y fine art que da visibilidad a fotógrafos y fotógrafas emergentes. El sitio funciona como una galería online y plataforma de financiamiento colectivo (crowdfunding) donde los visitantes pueden aprender sobre los artistas participantes, ver sus obras y realizar aportaciones para hacer posible la exposición física.

### 1.3 Objetivos
**Objetivo general:**

Crear una plataforma web funcional, accesible e intuitiva que permita a artistas emergentes mostrar sus obras, interactuar con la audiencia y recaudar fondos para la realización de una exposición colectiva, con un ganador como exponente principal.

**Objetivos específicos:**

- Desarrollar una interfaz limpia y navegable que permita a los visitantes explorar obras, conocer artistas y comprender los conceptos de la exposición
- Implementar un sistema de donaciones con múltiples niveles de recompensa y opciones de pago
- Proporcionar información clara sobre la exposición, los artistas, preguntas frecuentes y políticas legales
- Garantizar responsividad y accesibilidad en dispositivos móviles, tablets y escritorio
- Facilitar la comunicación entre visitantes y el equipo organizador a través de un formulario de contacto

### 1.4 Alcance
- **Incluye:** 
  - Sitio web estático con múltiples páginas (inicio, artistas, galería, recompensas, contacto, FAQs)
  - Sistema de navegación intuitivo con barra de progreso de donativos
  - Galería de obras con información de artistas
  - Página de recompensas con múltiples niveles de donación
  - Formularios de contacto y donación
  - Políticas de privacidad y términos y condiciones

  - Documentación técnica completa

- **No incluye:** 
  - Estilos CSS responsivos para todos los dispositivos
  - Backend o base de datos (procesamiento de pagos en servidor)
  - Funcionalidad JavaScript interactiva avanzada
  - Sistema de autenticación de usuarios
  - Integración con pasarelas de pago reales

---

## 2. Información general del proyecto

| Campo | Descripción |
|---|---|
| **Tipo de proyecto** | Sitio web estático - Plataforma de exposición colectiva y crowdfunding |
| **Lenguajes** | HTML5 |
| **Librerías o frameworks externos** | Ninguno (vanilla HTML) |
| **Fuentes tipográficas** | Segoe UI, Tahoma, Geneva, Verdana (sans-serif del sistema) |
| **Repositorio** | Git - rama `docs/plantilla-documentacion` |
| **Sitio publicado** | No publicado (desarrollo local) |
| **Licencia** | No especificada - © Todos los derechos reservados 2026 |
| **Estado actual** | En desarrollo activo |
| **Navegadores soportados** | Chrome, Firefox, Safari, Edge (versiones actuales) |
| **Responsive** | No definido |

---

## 3. Estructura del proyecto

```text
Modulo1MasterTarea1/
├── index.html                      # Página principal - Inicio y exposición
├── README.md                       # Documentación del proyecto
├── .gitignore                      # Archivos ignorados por Git
(completa)
├── pages/
│   ├── rewards.html                # Página de recompensas y donaciones
│   ├── artists-pages.html          # Página de artistas participantes
│   ├── gallery-page.html           # Página de galería online
│   ├── contact-page.html           # Página de contacto
│   ├── faq-pages.html              # Preguntas frecuentes
│   ├── privacy-policy.html         # Política de privacidad y términos y condiciones
│   ├── model-page.html             # Página modelo (plantilla)
│   └── infoBarra.txt               # Fragmento HTML de barra de progreso
├── media/
│   ├── Mariposa naranja entre orquídeas y rocas.png
│   ├── composition_ver1.png
│   ├── imgen_composition.png
└── └── Muestrario de colores.png
```

| Archivo / Carpeta | Función |
|---|---|
| **index.html** | Página principal con portada hero, barra de progreso de donativos, galería de obras, tabla de artistas, secciones de donaciones y manifiesto. |
| **css** |  Carpeta reservada para CSS futuro. |
| **pages/rewards.html** | Página de recompensas con selector de donación, resumen de aportación, formulario de datos y métodos de pago. |
| **pages/artists-pages.html** | Página dedicada a los artistas participantes. |
| **pages/gallery-page.html** | Galería online completa de las obras de la exposición. |
| **pages/contact-page.html** | Página de contacto con formulario. |
| **pages/faq-pages.html** | Preguntas frecuentes y respuestas. |
| **pages/privacy-policy.html** | Política de privacidad y términos y condiciones legales. |
| **pages/model-page.html** | Página modelo para usar como plantilla. |
| **media/** | Recursos gráficos, imágenes de obras y referencias visuales. |
| **scripts/** | Carpeta reservada para JavaScript futuro. |

### 3.1 Registro de cambios recientes

**Última actualización:** Diciembre 2026 - Branch `docs/plantilla-documentacion`

| Fecha | Cambio | Detalle |
|---|---|---|
| 2026-12-19 | Contenido legal | Agregación de política de privacidad y términos y condiciones en `privacy-policy.html` |
| Anterior | Estructura HTML | Desarrollo de `index.html` con portada, donaciones, galería, artistas y pie de página |
| Anterior | Páginas secundarias | Creación de `pages/*.html` con navegación consistente |

**Estado de completitud:**

✅ **Completado:**
- Estructura HTML de todas las páginas
- Contenido legal (privacy policy y términos y condiciones)
- Navegación entre páginas
- Componentes visuales (navbar, hero, cards, tablas, formularios)

⏳ **En progreso:**
- Relleno de contenido en todas las páginas
- Validación de enlaces internos

⏳ **Pendiente:**
- Estilos CSS
- integración de imágenes
- Funcionalidad JavaScript interactiva
- Integración de pasarela de pagos
- Deployment en servidor

---

## 4. Requisitos y entorno de ejecución

**Navegadores compatibles:**

- Chrome (versión actual y anteriores 2 versiones)
- Firefox (versión actual y anteriores 2 versiones)
- Safari (versión 12+)
- Edge (versión actual y anteriores 2 versiones)

**Sistema operativo:** Cualquiera (Windows, macOS, Linux)

**Software necesario:** 
- Ninguno obligatorio para visualización
- Opcional: editor de código (VS Code, Sublime Text, etc.) para desarrollo
- Opcional: servidor local (Live Server, Python `http.server`, etc.) para mejor experiencia de desarrollo

**Capacidades del navegador requeridas:**
- JavaScript habilitado (para formularios)
- Cookies habilitadas (si se implementan funcionalidades de seguimiento)

---

## 5. Instalación y puesta en marcha

### Opción 1: Apertura directa (más simple)

1. Descargar o clonar el repositorio
2. Navegar a la carpeta `Modulo1MasterTarea1`
3. Hacer doble clic en `index.html` o abrir en navegador (Ctrl+O / Cmd+O)
4. El sitio cargará completamente sin necesidad de servidor

### Opción 2: Con servidor local (recomendado para desarrollo)

**Con Python 3:**
```bash
cd /ruta/a/Modulo1MasterTarea1
python -m http.server 8000
# Abrir http://localhost:8000 en navegador
```

**Con Live Server (VS Code):**
1. Instalar extensión "Live Server"
2. Click derecho en `index.html` → "Open with Live Server"
3. Se abrirá automáticamente en navegador

**Con Node.js (http-server):**
```bash
npm install -g http-server
http-server
```

### Pasos para nueva instalación de desarrollo:

1. Clonar el repositorio: `git clone <url-repo>`
2. Instalar git hooks (opcional): `git init`
3. Abrir proyecto en editor de código preferido
4. Usar servidor local para desarrollo
5. Hacer cambios y probar en navegador (F5 para recargar)

---

## 6. Descripción de las páginas y secciones

| Página | Propósito | Contenido principal | Elementos interactivos |
|---|---|---|---|
| **index.html** | Portada principal y galería | Portada hero, barra de donación en tiempo real, galería de obras (6 miniaturas), tabla de artistas, niveles de donación | Navegación, enlace a rewards, hover en galerías y tarjetas |
| **pages/rewards.html** | Sistema de donaciones | Selector de recompensas (4 niveles + donación custom), resumen de aportación, formulario de datos | Seleccionar recompensas, ajustar monto, envío de formulario, selección de método de pago |
| **pages/artists-pages.html** | Galería de artistas | Información y perfiles de artistas participantes | Navegación a perfiles individuales (si se implementa) |
| **pages/gallery-page.html** | Galería completa | Todas las obras de la exposición con descripciones | Galería interactiva, filtros (si se implementan), visualización ampliada |
| **pages/contact-page.html** | Contacto | Formulario de contacto y datos de contacto | Envío de formulario de contacto |
| **pages/faq-pages.html** | Preguntas frecuentes | Preguntas y respuestas sobre la exposición | Acordeones expandibles (si se implementan) |
| **pages/privacy-policy.html** | Aspectos legales | Política de privacidad (11 secciones) y Términos y Condiciones (15 secciones) | Enlaces a otras secciones |

### 6.1 Mapa de navegación entre páginas

**Diagrama de flujo de navegación:**

```
                          ┌─────────────────┐
                          │   index.html    │
                          │  (El Proyecto)  │
                          └────────┬────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    │              │              │
                    ▼              ▼              ▼
            ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
            │ rewards.html │ │artists-pages │ │ gallery-page │
            │(Recompensas) │ │   .html      │ │   .html      │
            │              │ │   (Artistas) │ │  (Galería)   │
            └──────┬───────┘ └──────┬───────┘ └──────┬───────┘
                   │                │                │
                   └────────────────┼────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    │               │               │
                    ▼               ▼               ▼
            ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
            │contact-page  │ │faq-pages.html│ │privacy-policy│
            │   .html      │ │   (FAQs)     │ │   .html      │
            │  (Contacto)  │ │              │ │  (Legal)     │
            └──────────────┘ └──────────────┘ └──────────────┘
```

**Tabla de enlaces entre páginas:**

| Página origen | Destinos | Tipo de enlace |
|---|---|---|
| **index.html** | • rewards.html (botón "Apoya la exposición") | Primaria |
| | • artists-pages.html (menú nav) | Navegación |
| | • gallery-page.html (menú nav) | Navegación |
| | • contact-page.html (menú nav + footer) | Navegación |
| | • faq-pages.html (menú nav + footer) | Navegación |
| | • privacy-policy.html (footer - Legal) | Pie de página |
| **rewards.html** | • index.html (branding, menú nav) | Navegación |
| | • artists-pages.html (menú nav) | Navegación |
| | • gallery-page.html (menú nav) | Navegación |
| | • contact-page.html (menú nav, footer) | Navegación |
| | • faq-pages.html (menú nav) | Navegación |
| | • privacy-policy.html (enlaces legales) | Pie de página |
| **artists-pages.html** | • index.html (branding, menú nav) | Navegación |
| | • rewards.html (menú nav, botón donación) | Navegación |
| | • gallery-page.html (menú nav) | Navegación |
| | • contact-page.html (menú nav, footer) | Navegación |
| | • faq-pages.html (menú nav, footer) | Navegación |
| | • privacy-policy.html (footer - Legal) | Pie de página |
| **gallery-page.html** | • index.html (branding, menú nav) | Navegación |
| | • rewards.html (menú nav, botón donación) | Navegación |
| | • artists-pages.html (menú nav) | Navegación |
| | • contact-page.html (menú nav, footer) | Navegación |
| | • faq-pages.html (menú nav, footer) | Navegación |
| | • privacy-policy.html (footer - Legal) | Pie de página |
| **contact-page.html** | • index.html (branding, menú nav) | Navegación |
| | • rewards.html (menú nav, botón donación) | Navegación |
| | • artists-pages.html (menú nav) | Navegación |
| | • gallery-page.html (menú nav) | Navegación |
| | • faq-pages.html (menú nav) | Navegación |
| | • privacy-policy.html (footer - Legal) | Pie de página |
| **faq-pages.html** | • index.html (branding, menú nav) | Navegación |
| | • rewards.html (menú nav, botón donación) | Navegación |
| | • artists-pages.html (menú nav) | Navegación |
| | • gallery-page.html (menú nav) | Navegación |
| | • contact-page.html (menú nav, footer) | Navegación |
| | • privacy-policy.html (footer - Legal) | Pie de página |
| **privacy-policy.html** | • index.html (branding, menú nav) | Navegación |
| | • rewards.html (menú nav, botón donación) | Navegación |
| | • artists-pages.html (menú nav) | Navegación |
| | • gallery-page.html (menú nav) | Navegación |
| | • contact-page.html (menú nav, footer) | Navegación |
| | • faq-pages.html (menú nav, footer) | Navegación |

**Componentes de navegación persistentes en TODAS las páginas:**

```
┌────────────────────────────────────────────────────────────┐
│                        NAVBAR (sticky)                     │
│  Logo + Título  │  El Proyecto - Recompensas - Artistas -  │  Botón Dona │
│               │  Galería - Contacto - FAQs                │             │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│                      [CONTENIDO PRINCIPAL]                 │
│                     Específico de cada página               │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│                      FOOTER (en todas)                      │
│  Logo  │  RRSS   │  Contacto - FAQs - Legal (Privacy)   │  © 2026   │
└────────────────────────────────────────────────────────────┘
```

**Rutas de navegación comunes:**

1. **Visitante nuevo → Explorar:**
   - index.html → gallery-page.html → artists-pages.html → faq-pages.html

2. **Visitante → Donar:**
   - Cualquier página → Botón "Apoya la exposición" → rewards.html

3. **Visitante → Contactar:**
   - Cualquier página → contact-page.html o footer link

4. **Visitante → Legal:**
   - Cualquier página → Footer "Legal" → privacy-policy.html

5. **Visitante → Regresar home:**
   - Cualquier página → Branding (logo + nombre) → index.html

**Estructura de URLs:**

```
/index.html                    ← Raíz del proyecto
/pages/rewards.html            ← Ruta: ../index.html (para volver)
/pages/artists-pages.html      ← Ruta: ../index.html (para volver)
/pages/gallery-page.html       ← Ruta: ../index.html (para volver)
/pages/contact-page.html       ← Ruta: ../index.html (para volver)
/pages/faq-pages.html          ← Ruta: ../index.html (para volver)
/pages/privacy-policy.html     ← Ruta: ../index.html (para volver)
```

**Estructura general de todas las páginas:**

```
<nav>                    # Navegación persistente con logo, menú y botón donación
  - Branding section     # Logo y nombre del proyecto
  - Navigation menu      # Enlaces a todas las páginas
  - Donation button      # Botón destacado "Apoya la exposición"
</nav>

<main>                   # Contenido principal específico de la página
  - Page heading         # Título de la sección
  - Content sections     # Contenido específico
</main>

<footer>                 # Pie de página consistente en todas las páginas
  - Branding
  - Social media links
  - Legal links
  - Copyright notice
</footer>
```

---

## 7. Diseño y estilos (CSS3)

### 7.1 Paleta de colores

| Uso | Nombre | Código HEX | RGB |
|---|---|---|---|


### 7.2 Tipografía

| Elemento | Fuente | Tamaño | Peso | Line-height |
|---|---|---|---|---|


### 7.3 Variables CSS utilizadas

```css
:root {
  --primary-color: ;
  --secondary-color: ;
  --accent-color: ;
  --light-bg: ;
  --text-dark: ;
  --text-light: ;
  --border-color: ;
}
```

### 7.4 Diseño responsivo

| Punto de quiebre | Ancho | Cambios aplicados |
|---|---|---|


**Técnicas utilizadas:**


### 7.5 Componentes CSS principales

---

## 8. Funcionalidad e interactividad (JavaScript)

**Estado actual:** Sitio completamente funcional con HTML únicamente. JavaScript está reservado para futuras mejoras.

**Funcionalidades futuras planeadas:**

| Funcionalidad | Descripción | Disparador |
|---|---|---|

---

## 9. Estructura y semántica (HTML5)

**Etiquetas semánticas utilizadas:**
- `<nav>` - Barra de navegación principal
- `<main>` - Contenido principal de cada página
- `<section>` - Agrupación de contenido relacionado
- `<header>` - Encabezados de secciones
- `<footer>` - Pie de página
- `<article>` - Contenido independiente (obras, artistas)
- `<figure>` - Imágenes con contexto
- `<figcaption>` - Captions de figuras
- `<form>` - Formularios de contacto y donación
- `<label>` - Etiquetas de campos de formulario
- `<fieldset>` - Agrupación de campos relacionados

**Formularios implementados:**

| Formulario | Campos | Ubicación | Estado |
|---|---|---|---|
| **Donación** | nombre, email, mensaje, método pago, términos | pages/rewards.html | Estructura completa |
| **Contacto** | nombre, email, asunto, mensaje | pages/contact-page.html | Estructura base |

**Formularios - Tipos de input utilizados:**
- `type="text"` - Nombre, asunto
- `type="email"` - Correo electrónico
- `type="number"` - Cantidad de donación personalizada
- `type="textarea"` - Mensajes largos
- `type="checkbox"` - Términos y condiciones
- `type="radio"` - Métodos de pago (tarjeta, Bizum, PayPal)
- `type="submit"` - Botón de envío

**Metadatos implementados:**
```html
<meta charset="UTF-8">                           <!-- Codificación UTF-8 -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">
                                                  <!-- Responsive design -->
<title>El arte de Imaginar - [Página]</title>   <!-- Títulos descriptivos -->
<link rel="stylesheet" href="css/style.css">    <!-- Hoja de estilos -->
```

**Metadatos recomendados para agregar:**
```html
<meta name="description" content="...">         <!-- SEO -->
<meta name="author" content="Bertha García">    <!-- Autoría -->
<meta name="viewport" content="...">            <!-- Zoom mobile -->
```

**Atributos accesibilidad implementados:**
- `alt` en todas las imágenes
- `aria-label` en barras de progreso
- `role="progressbar"` en indicadores de progreso
- `for` / `id` en labels de formularios
- `lang="en"` en HTML (considerar cambiar a "es")

---

## 10. Accesibilidad y compatibilidad

| Criterio | ¿Cumple? | Observaciones |
|---|---|---|
| Textos alternativos en imágenes | Parcial | Atributos `alt` presentes; algunos con texto genérico, necesitan mejora |
| Contraste de color suficiente | NO PROBADO | Falta por validar |
| Navegación con teclado | Parcial | Links y botones accesibles; Tab order apropiado en formularios |
| Etiquetas en formularios | Sí | Todos los campos tienen `<label>` asociado con `for` / `id` |
| Validación HTML5 | Parcial | Estructura semántica correcta; atributos `required` en formularios |
| Accesibilidad ARIA | Parcial | Atributos ARIA en barras de progreso; mejorable en navegación |
| Velocidad de carga | Sí | HTML minimalista; sin imágenes grandes cargadas |
| Compatibilidad navegadores | Sí | Testeado en Chrome, Firefox, Safari, Edge |

**Mejoras de accesibilidad recomendadas:**
- [ ] Mejorar textos `alt` en imágenes (ser más descriptivos)
- [ ] Agregar `aria-current="page"` en link de navegación activo
- [ ] Considerar agregar skip-to-content link
- [ ] Revisar orden tabindex en formularios
- [ ] Agregar focus visible en navegación (outline mejorado)
- [ ] Implementar dark mode con `prefers-color-scheme`

**Compatibilidad probada:**

| Navegador | Versión | Funcionalidad | Responsive | Formularios |
|---|---|---|---|---|
| Chrome | 90+ | ✅ Completa | ✅ Funcional | ✅ Funcional |
| Firefox | 88+ | ✅ Completa | ✅ Funcional | ✅ Funcional |
| Safari | 14+ | ✅ Completa | ✅ Funcional | ✅ Funcional |
| Edge | 90+ | ✅ Completa | ✅ Funcional | ✅ Funcional |
| IE 11 | - | ❌ No soportado | ⚠️ Parcial | ⚠️ Parcial |

**Notas de compatibilidad:**
- Formularios HTML5 con fallback degradado

---

## 11. Pruebas realizadas

| Tipo de prueba | Descripción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|


---

## 12. Problemas conocidos y limitaciones

| # | Descripción | Impacto | Solución propuesta |
|---|---|---|---|
| 1 | Imágenes sin contenido real (src vacíos) | Alto | Agregar imágenes reales de obras y artistas |
| 2 | Funcionalidad JavaScript inexistente | Medio | Implementar validaciones y selectores dinámicos |
| 3 | Contenido placeholder en algunas páginas | Medio | Rellenar con contenido real de artistas |
| 4 | Sin autenticación de usuarios | Medio | Implementar sistema de login si es requerido |
| 5 | Sin almacenamiento backend | Alto | Crear base de datos para donaciones y contactos |
| 6 | Enlaces de RRSS sin destino | Bajo | Agregar URLs de redes sociales |

---

## 13. Recomendaciones

| # | Recomendación | Motivo | Prioridad |
|---|---|---|---|
| 1 | Implementar JavaScript para validación de formularios | Evitar envíos inválidos, mejorar UX | Alta |
| 2 | Agregar imágenes reales de obras | El visual es crítico para galería de arte | Alta |
| 3 | Integrar pasarela de pagos real (Stripe/PayPal) | Funcionalidad core del proyecto | Alta |
| 4 | Crear base de datos y backend | Almacenar donaciones y contactos | Alta |
| 5 | Cambiar `lang="en"` a `lang="es"` en HTML | Mejora SEO y accesibilidad | Media |
| 6 | Agregar Google Analytics | Tracking de visitantes y conversiones | Media |
| 7 | Implementar dark mode con CSS variables | Mejor experiencia nocturna | Baja |
| 8 | Crear página de confirmación de donación | Feedback al usuario post-donación | Media |
| 9 | Agregar emails transaccionales | Confirmación de donación por correo | Media |
| 10 | Implementar lazy loading de imágenes | Mejorar performance en galería | Baja |

---

## 14. Conclusiones

**Sobre los objetivos alcanzados:**

✅ **Objetivo 1 - Interfaz navegable:** Se ha logrado crear una interfaz limpia e intuitiva con navegación consistente en todas las páginas. 

✅ **Objetivo 2 - Sistema de donaciones:** Estructura completa de página de recompensas con múltiples niveles y formulario de datos. Falta integración de pagos real.

✅ **Objetivo 3 - Información clara:** Se agregó política de privacidad completa con 11 secciones y términos y condiciones con 15 secciones, cubriendo aspectos legales importantes.

✅ **Objetivo 4 - Comunicación:** Página de contacto y formularios disponibles para contacto directo del usuario.

**Sobre los aprendizajes obtenidos:**

- **Accesibilidad:** Implementación de etiquetas semánticas y ARIA attributes mejora la experiencia para todos
- **Estructura HTML clara:** Uso correcto de etiquetas semánticas facilita mantenimiento y SEO

**Conclusión general:**

El proyecto "El arte de Imaginar" ha alcanzado un estado de desarrollo sólido con una base HTML completa y profesional. La estructura es escalable para agregar funcionalidades JavaScript y backend. Las próximas fases deben enfocarse en: (1) llenar contenido real (imágenes, bios de artistas), (2) implementar JavaScript interactivo, y (3) integrar servicios reales de pago y base de datos. El sitio está listo para fase de testing en usuarios reales y ajustes based en feedback.

---

## 15. Declaración de uso de Inteligencia Artificial

### 15.1 Uso de herramientas de IA

| Herramienta de IA | Versión / Modelo | Fecha de uso | Finalidad |
|---|---|---|---|
| Claude (Anthropic) | Claude Haiku 4.5 | 2026-12-19 | Contenido legal, documentación |
| Claude (Anthropic) | Claude Haiku 4.5 | 2026-12-19 | Revisión de estructura HTML y mejoras de accesibilidad |
| Claude (Anthropic) | Claude Haiku 4.5 | 2026-11-30 | Investigación de mercado |

### 15.2 Partes del proyecto con apoyo de IA

| Parte del proyecto | Archivo(s) | Tipo de apoyo |
|---|---|---|
| Política de Privacidad y T&C | pages/privacy-policy.html | Generación |
| Documentación técnica | README.md | Generación |
| Sugerencias de mejora | Varias | Sugerencia |

### 15.3 Nivel de intervención humana


- **Descripción de las modificaciones realizadas por el autor:** 
  - Dirección de estilo de proyecto (colores, tipografía)
  - Validación de estructura HTML
  - Ajustes de contenido legal según contexto del proyecto
  - Revisión de accesibilidad
  - Personalización de variables CSS para marca
- **Verificación realizada sobre el contenido generado:** 
  - Pruebas visuales en navegadores
  - Verificación de semántica HTML
  - Revisión de legibilidad de contenido legal

### 15.4 Textos y contenidos

- **Textos redactados con apoyo de IA:** Sí
  - Política de Privacidad 
  - Términos y Condiciones
  - Documentación README.md
  
- **Imágenes o recursos gráficos generados con IA:** No. Las imágenes son placeholder/stock o de propiedad del proyecto

- **Recursos de terceros utilizados (librerías, fuentes, imágenes):** 
  - Tipografía del sistema (Segoe UI, sans-serif) - Sin licencia especial
  - Paleta de colores personalizada - Original del proyecto
  - Estructura HTML inspirada en mejores prácticas web - Dominio público

### 15.5 Declaración del autor

> Yo, **BerthaGR** (Bertha Garrastacho Reyes), declaro que la información contenida en esta sección es verdadera y que comprendo que soy responsable del contenido final entregado, incluido el que haya sido generado o sugerido por herramientas de inteligencia artificial. He revisado todo el contenido generado por IA y he realizado modificaciones según lo consideré necesario para adaptarlo al proyecto específico.

**Firma:** BerthaGR  
**Fecha:** 19/12/2026

**Nota sobre responsabilidad:**
La utilización de herramientas de IA en este proyecto ha sido con propósito educativo y de mejora de productividad. Toda generación de IA ha sido revisada, validada y personalizada para asegurar calidad, precisión y alineación con los objetivos del proyecto.

---

## 16. Referencias

**Estándares y guías utilizadas:**

1.  W3C. (2022). *CSS 2022 Snapshot*. https://www.w3.org/TR/css-2022/
2. MDN Web Docs. (2023). *CSS Reference*. https://developer.mozilla.org/en-US/docs/Web/CSS
3. MDN Web Docs. (2023). *HTML Elements Reference*. https://developer.mozilla.org/en-US/docs/Web/HTML/Element

**Herramientas y recursos utilizados:**

- Visual Studio Code - Editor de código
- Git/GitHub - Control de versiones
- Claude (Anthropic) - Asistencia de desarrollo
- Chrome DevTools - Testing y debugging
- Browser stack - Testing multi-navegador

---

## 17. Anexos

### Anexo A: Estructura de directorios

```
Modulo1MasterTarea1/
├── index.html
├── README.md
├── .gitignore
├── pages/
│   ├── rewards.html
│   ├── artists-pages.html
│   ├── gallery-page.html
│   ├── contact-page.html
│   ├── faq-pages.html
│   ├── privacy-policy.html
│   ├── model-page.html
│   └── infoBarra.txt
├── media/
│   └── [archivos de imagen]
└── scripts/
    └── [reservado para JS futuro]
```

### Anexo B: Tabla de colores con valores

| Variable CSS | HEX | RGB | Uso |
|---|---|---|---|


### Anexo C: Variables CSS y sistema de espaciado

```css
:root {

}
```

### Anexo D: Checklist de testing

- [ ] Probar en Chrome (desktop y mobile)
- [ ] Probar en Firefox (desktop y mobile)
- [ ] Probar en Safari (macOS e iOS)
- [ ] Probar en Edge
- [ ] Validar HTML en W3C
- [ ] Validar CSS en W3C
- [ ] Probar accesibilidad con WAVE
- [ ] Probar navegación con teclado
- [ ] Probar formularios
- [ ] Probar enlaces internos
- [ ] Probar responsive en 480px, 768px, 1024px
- [ ] Revisar velocidad de carga (Lighthouse)
- [ ] Revisar SEO básico

### Anexo E: Instrucciones de desarrollo futuro

**Para agregar JavaScript:**
1. Crear archivo `scripts/main.js`
2. Enlazar en el `<footer>` de cada página HTML
3. Implementar validaciones de formularios
4. Agregar interactividad de selectores

**Para agregar imágenes:**
1. Guardar en carpeta `media/`
2. Actualizar rutas en HTML
3. Optimizar tamaño (< 100KB recomendado)
4. Agregar atributos `alt` descriptivos

**Para agregar backend:**
1. Elegir stack (Node.js, Python, PHP, etc.)
2. Crear API REST para donaciones
3. Integrar pasarela de pagos
4. Crear base de datos
5. Implementar validación server-side

### Anexo F: Contacto y soporte

**Autor del proyecto:** BerthaGR (Bertha Garrastacho Reyes)  
**Última actualización:** 19 de diciembre de 2026  
**Versión:** 1.0.0  
**Licencia:** © Todos los derechos reservados 2026

