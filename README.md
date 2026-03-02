# Médico Online - Landing Page

Landing page estática de alta conversión para **Médico Online**, una plataforma integral de telemedicina y bienestar humano.

## 🚀 Tecnologías

- **Astro 5.17** - Framework estático moderno
- HTML5 semántico
- CSS moderno con variables CSS
- Grid y Flexbox para layouts responsivos
- Sin dependencias de JavaScript en el frontend

## 📋 Características

- ✅ Diseño 100% responsivo (mobile-first)
- ✅ HTML5 semántico (header, nav, main, section, footer)
- ✅ CSS con variables personalizadas
- ✅ Optimizado para GitHub Pages
- ✅ SEO optimizado con meta tags
- ✅ Componentes reutilizables en Astro

## 🏗️ Estructura del Proyecto

```
/
├── public/
├── src/
│   ├── components/
│   │   ├── Header.astro
│   │   ├── Hero.astro
│   │   ├── Services.astro
│   │   ├── Benefits.astro
│   │   ├── HowItWorks.astro
│   │   ├── Testimonials.astro
│   │   ├── CTA.astro
│   │   ├── Contact.astro
│   │   └── Footer.astro
│   ├── pages/
│   │   └── index.astro
│   └── styles/
│       └── global.css
├── astro.config.mjs
└── package.json
```

## 🛠️ Comandos

Todos los comandos se ejecutan desde la raíz del proyecto en la terminal:

| Comando                | Acción                                           |
|:-----------------------|:-------------------------------------------------|
| `npm install`          | Instala las dependencias                         |
| `npm run dev`          | Inicia el servidor de desarrollo en `localhost:4321` |
| `npm run build`        | Genera el sitio estático en `./docs`            |
| `npm run preview`      | Vista previa del build antes de desplegar       |

## 🚀 Inicio Rápido

1. **Instalar dependencias:**
   ```bash
   npm install
   ```

2. **Iniciar servidor de desarrollo:**
   ```bash
   npm run dev
   ```
   Abre [http://localhost:4321](http://localhost:4321) en tu navegador.

3. **Generar sitio estático:**
   ```bash
   npm run build
   ```
   El sitio se genera en la carpeta `docs/` lista para GitHub Pages.

## 🌐 Deployment en GitHub Pages

El proyecto está configurado para desplegarse automáticamente en GitHub Pages:

1. El sitio se genera en la carpeta `/docs` (configurado en `astro.config.mjs`)
2. En GitHub, ve a Settings > Pages
3. Selecciona la rama `main` y la carpeta `/docs`
4. El sitio estará disponible en: `https://mbarriosRojas.github.io/medic-online/`

## ⚙️ Configuración

La configuración de Astro está en `astro.config.mjs`:

- `output: 'static'` - Genera un sitio estático
- `outDir: 'docs'` - Carpeta de salida para GitHub Pages
- `site` - URL base del sitio
- `base` - Path base para assets

## 📱 Secciones de la Landing Page

1. **Hero** - Llamada a la acción principal con estadísticas
2. **Servicios** - Grid de servicios médicos disponibles
3. **Beneficios** - Por qué elegir Médico Online
4. **Cómo Funciona** - Proceso en 3 pasos
5. **Testimonios** - Reseñas de pacientes
6. **CTA** - Llamada a la acción secundaria
7. **Contacto** - Formulario y métodos de contacto
8. **Footer** - Enlaces y redes sociales

## 🎨 Personalización

Los colores principales se pueden modificar en `src/styles/global.css`:

```css
:root {
  --color-primary: #0066cc;
  --color-secondary: #00c896;
  --color-accent: #ff6b6b;
  /* ... más variables */
}
```

## 📄 Licencia

Este proyecto fue creado para Médico Online.

---

Desarrollado con ❤️ usando Astro
