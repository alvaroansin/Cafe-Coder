# ☕ Coder Café — Proyecto Final de Desarrollo Web

Coder Café es un proyecto de una cafetería ficticia desarrollado durante el curso de Desarrollo Web de Coderhouse.

La idea nace de combinar dos mundos: la pasión por el café y la tecnología, creando un espacio donde las personas puedan disfrutar, trabajar, estudiar y compartir nuevas ideas.

Este proyecto refleja mi evolución durante el curso, aplicando los conocimientos adquiridos en cada módulo hasta conseguir un sitio web completo, responsive y con una identidad visual propia.

## 🌐 Sitio publicado

El proyecto está disponible en las siguientes plataformas:

- **Vercel:** https://cafecoder.vercel.app
- **GitHub Pages:** https://alvaroansin.github.io/Cafe-Coder/

## 📸 Screenshots

https://prnt.sc/vWsLD_vL30sd

## 📄 Páginas del sitio

- **Inicio:** presentación de Coder Café, carrusel de imágenes, especialidades y acceso a los principales servicios.
- **Menú:** selección de cafés, desayunos y bebidas con sus respectivos precios e información sobre alérgenos.
- **Envíos:** información sobre pedidos a domicilio, pasos para realizar un pedido, costes de envío y contacto mediante WhatsApp.
- **Contacto:** teléfono, correo electrónico, dirección y diferentes opciones de atención al cliente.
- **Sobre nosotros:** historia de la cafetería, evolución desde sus comienzos, filosofía y valores.

## 🛠️ Tecnologías utilizadas

- **HTML5:** estructura semántica y organización del contenido.
- **CSS3:** diseño visual, colores, tipografías y estilos personalizados.
- **SASS / SCSS:** arquitectura modular y reutilización de estilos.
- **Flexbox:** distribución y alineación de elementos.
- **CSS Grid:** organización de las páginas mediante `grid-template-areas` y `grid-area`.
- **Bootstrap 5.3:** navbar responsive, carrusel, botones y modal de alérgenos.
- **Animate.css:** incorporación de animaciones en las páginas.
- **Google Fonts:** tipografía PT Serif Caption.
- **Git:** control de versiones y seguimiento de los cambios.
- **GitHub:** alojamiento y gestión del repositorio.
- **GitHub Pages:** publicación del sitio web.
- **Node.js y npm:** gestión de dependencias y compilación de Sass.

## 🎨 Diseño e identidad visual

Para el diseño de Coder Café elegí una estética moderna inspirada en la tecnología, combinando un ambiente oscuro con colores que representan la identidad de la cafetería.

| Color | Código | Utilización |
|---|---|---|
| Fondo oscuro | `#0B1118` | Fondo principal |
| Naranja | `#FF7A18` | Títulos, botones y elementos destacados |
| Azul celeste | `#38DBF8` | Textos y elementos informativos |

También desarrollé una identidad visual propia mediante imágenes personalizadas con el logotipo de Coder Café, incorporándolo en tazas, vasos, bolsas y uniformes.

Las fotografías están optimizadas en formato WebP para reducir su peso y favorecer el rendimiento del sitio.

## 📱 Diseño responsive

El proyecto fue desarrollado siguiendo un enfoque **mobile-first**, adaptando el contenido a diferentes tamaños de pantalla.

- Diseño de una columna en dispositivos móviles.
- Adaptación de tarjetas y contenidos a tablets.
- Distribución de múltiples columnas en ordenadores.
- Media queries para los diferentes tamaños de pantalla.
- Imágenes y carrusel adaptables al ancho disponible.
- Barra de navegación con menú hamburguesa.
- Uso de unidades relativas y `gap` para mantener una distribución ordenada.

El objetivo fue conseguir una experiencia de navegación cómoda y mantener una estética uniforme en las cinco páginas.

## 🧩 Arquitectura SCSS

Los estilos están organizados mediante una arquitectura modular, separando las diferentes responsabilidades del diseño.

Durante el desarrollo apliqué:

- Variables para colores, tipografías y medidas.
- Nesting o anidamiento de selectores.
- Mixins con parámetros.
- Reutilización de estilos mediante `@extend`.
- Operadores de Sass.
- Partials para organizar los estilos.
- Importación de módulos mediante `@use`.
- Media queries integradas en los componentes.
- Pseudoclases como `:hover`, `:active`, `:focus`, `:visited`, `:first-child` y `:nth-child`.

El archivo `main.scss` funciona como punto de entrada para la importación de los diferentes módulos.

## ✨ Animaciones e interactividad

Para mejorar la experiencia visual del usuario incorporé diferentes animaciones y transiciones:

- Animación personalizada de apertura del logotipo.
- Animaciones mediante `@keyframes`.
- Transformaciones y transiciones CSS.
- Efectos al pasar el cursor sobre tarjetas y botones.
- Animaciones mediante la librería Animate.css.
- Carrusel de imágenes de Bootstrap.
- Modal informativo de alérgenos.
- Menú de navegación responsive.

## 🔍 SEO y accesibilidad

Durante la etapa final del proyecto también trabajé en mejorar la estructura, el posicionamiento y la accesibilidad del sitio.

- Títulos únicos y descriptivos para cada página.
- Metadescripciones personalizadas.
- Palabras clave relacionadas con el contenido.
- Atributos `alt` descriptivos en las imágenes.
- Etiquetas HTML semánticas.
- Jerarquía de encabezados.
- Enlaces descriptivos.
- Optimización de imágenes en formato WebP.

## 📂 Organización del proyecto

```text
Cafe-Coder/
├── index.html
├── pages/
│   ├── menu.html
│   ├── envios.html
│   ├── contacto.html
│   └── sobrenosotros.html
├── assets/
│   ├── icons/
│   └── images/
├── styles/
│   ├── main.css
│   └── main.css.map
├── scss/
│   ├── base/
│   ├── components/
│   ├── layout/
│   ├── utilities/
│   └── main.scss
├── package.json
└── README.md
```

## 🚀 Cómo ejecutar el proyecto

Clonar el repositorio:

```bash
git clone https://github.com/alvaroansin/Cafe-Coder.git
```

Acceder a la carpeta del proyecto:

```bash
cd Cafe-Coder
```

Instalar las dependencias:

```bash
npm install
```

Compilar los archivos SCSS:

```bash
npm run build
```

Finalmente, abrir el archivo `index.html` en el navegador o utilizar la extensión Live Server de Visual Studio Code.

## 📈 Evolución del proyecto

A lo largo del curso, Coder Café fue evolucionando desde una estructura básica de HTML y CSS hasta convertirse en un sitio web más completo.

Cada entrega me permitió incorporar nuevas herramientas, corregir errores y mejorar tanto la organización del código como el aspecto visual.

En la etapa final trabajé especialmente en la reorganización de las páginas, la ampliación de las imágenes principales, la mejora del carrusel, la uniformidad de los botones, la personalización de las fotografías y la ampliación del contenido.

Este proyecto representa no solo el resultado final del curso, sino también todo el proceso de aprendizaje que hubo detrás de cada modificación.

## 🙏 Agradecimientos

Quiero agradecer especialmente a los profesores **Abril Aiello y José Alvarez** por su dedicación, paciencia y acompañamiento durante todo el curso.

Gracias por compartir sus conocimientos, por las correcciones, las recomendaciones y por ayudarnos a mejorar en cada entrega.

Cada devolución fue una oportunidad para seguir aprendiendo, corregir errores y comprender mejor el mundo del desarrollo web.

Me llevo una gran experiencia y muchas ganas de seguir aprendiendo, desarrollando nuevos proyectos y creciendo dentro del mundo de la programación.

También quiero agradecer a Coderhouse y a todos los compañeros que formaron parte de este recorrido.

## 👨‍💻 Autor

**Álvaro Ansín**

Estudiante de Desarrollo Web — Coderhouse.

GitHub: https://github.com/alvaroansin

Proyecto Final — 2026.

---

*Good Coffee, Better Code.*

☕ Gracias por visitar Coder Café.
