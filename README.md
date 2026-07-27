# CONSERSA — Website Corporativo (Ruta A — Maritime Industrial Standard)

Prototipo estático funcional y navegable del nuevo sitio web corporativo de **CONSERSA**, reconstruido con alta fidelidad a partir del sistema de diseño visual **Ruta A — Corporativa portuaria / Maritime Industrial Standard** exportado desde Google Stitch.

---

## 🚀 Tecnología Utilizada
- **Core Framework**: [Astro 5.x](https://astro.build/) (Static Site Output)
- **Lenguaje**: TypeScript
- **Estilos**: Vanilla CSS con Variables de Tokens de Diseño (`src/styles/tokens.css`)
- **Tipografías**: Google Fonts (`IBM Plex Sans` y `Inter`)
- **Video**: HTML5 Video local optimizado con poster y fallback de accesibilidad
- **Despliegue**: Compatible con Vercel (`vercel.json`)

---

## 📋 Rutas Obligatorias Implementadas
- `/` — Inicio (Hero video, métricas, servicios Bento, ubicaciones, respaldo Ultramar, plataforma CTA)
- `/quienes-somos` — Historia, misión, visión, valores corporativos y respaldo Ultramar
- `/servicios` — Almacenaje, Inspección, Limpieza y Reparación de contenedores
- `/depots` — Infraestructura en Puerto Quetzal y Santo Tomás de Castilla
- `/contacto` — Formulario interactivo con validación frontend, honeypot y alertas
- `/404` — Página de error personalizada con estética corporativa

---

## 🔗 Acceso a Plataforma Externa
El botón **Acceso a plataforma** dirige a la plataforma existente:
- **URL**: `https://www.consersa-gua.com/` (`target="_blank" rel="noopener noreferrer"`)
- Ubicaciones: Header, tarjeta destacada en Homepage y Footer.

---

## 🛠️ Instalación y Ejecución Local

### Requisitos Previos
- Node.js `v18.0.0` o superior
- npm `v9.0.0` o superior

### Pasos
1. Clonar o acceder al repositorio:
   ```bash
   git clone https://github.com/Gdeleon11/consersa_ruta_a.git
   cd consersa_ruta_a
   ```
2. Instalar dependencias:
   ```bash
   npm install
   ```
3. Iniciar servidor de desarrollo:
   ```bash
   npm run dev
   ```
4. Abrir en el navegador: `http://localhost:4321`

### Build de Producción
Para verificar la compilación estática:
```bash
npm run build
```
Los archivos de salida listos para despliegue se generarán en la carpeta `dist/`.

---

## 📁 Estructura del Proyecto

```
/
├── public/
│   ├── favicon.svg
│   ├── robots.txt
│   ├── images/
│   │   ├── brand/               # Logos editables de CONSERSA y Ultramar
│   │   └── stitch-placeholder/  # Imágenes locales descargadas de Stitch
│   └── video/
│       ├── consersa-port-hero.mp4        # Video hero horizontal 720p
│       └── consersa-port-hero-poster.jpg # Poster frame de respaldo
├── src/
│   ├── components/
│   │   ├── Header.astro         # Encabezado navegable con menú móvil
│   │   ├── Footer.astro         # Pie de página corporativo
│   │   ├── HeroVideo.astro      # Componente de video hero con overlay
│   │   ├── ServiceCard.astro    # Tarjeta de servicio
│   │   ├── DepotCard.astro      # Tarjeta de instalaciones depot
│   │   ├── PlatformAccessCard.astro # Banner de acceso a plataforma
│   │   └── ContactForm.astro    # Formulario con honeypot y validación
│   ├── layouts/
│   │   └── BaseLayout.astro     # Layout HTML principal y meta SEO
│   ├── pages/                   # Rutas de la aplicación
│   └── styles/
│       ├── tokens.css           # Tokens Maritime Industrial Standard
│       ├── global.css           # Estilos globales y utilidades
│       └── components.css       # Estilos específicos de componentes
├── docs/                        # Documentación complementaria
├── vercel.json                  # Configuración de despliegue Vercel
├── package.json
└── README.md
```

---

## ⚙️ Guía de Modificaciones

### Cómo cambiar textos e información institucional
- Modifique las páginas en `src/pages/*.astro`.
- Los textos validados de Misión y Visión se encuentran en `src/pages/quienes-somos.astro`.

### Cómo reemplazar imágenes o logos
- Reemplace los archivos en `public/images/brand/` para logos corporativos.
- Para imágenes de contenido o depots, actualice `public/images/stitch-placeholder/`.

### Cómo reemplazar el video del Hero
- Reemplace `public/video/consersa-port-hero.mp4` por el nuevo archivo MP4 (mantenga formato horizontal muted/loop).
- Actualice el póster de respaldo en `public/video/consersa-port-hero-poster.jpg`.

### Cómo modificar la URL de la plataforma externa
- En `src/components/Header.astro`, `src/components/Footer.astro` y `src/components/PlatformAccessCard.astro`, actualice la constante `platformUrl`.

---

## 📝 Funcionamiento del Formulario Demo

Actualmente, el formulario en `/contacto`:
1. Valida campos obligatorios en el navegador (Nombre, Empresa, Correo, Teléfono, Mensaje, Privacidad).
2. Verifica un campo invisible **Honeypot** (`website_hp`) para evitar bots.
3. Muestra estado de carga y mensaje de éxito en pantalla sin almacenar datos ni conectarse a servidores de terceros.

### Cómo activar envío real en el futuro
Para conectar el formulario a un servicio de correo o CRM:
1. Modifique el script en `src/components/ContactForm.astro`.
2. Sustituya el `setTimeout` por una petición HTTP `fetch()` a la API del backend u Odoo 17.

---

## ☁️ Despliegue en Vercel
1. Conectar el repositorio **`Gdeleon11/consersa_ruta_a`** en Vercel Dashboard.
2. Vercel detectará la configuración de **Astro** automáticamente.
3. Desplegar desde la rama `main`.

---

## ⚠️ Advertencia y Limitaciones
- **Evaluación Visual**: Esta fase es exclusivamente para evaluación visual y funcional. No está conectada con Odoo, Odoo.sh ni CRM.
- **Ruta C Excluida**: No contiene ningún recurso ni estilo de la opción Ruta C.
- **Futura referencia Odoo 17**: Este proyecto servirá como guía de reconstrucción en plantillas QWeb, Bootstrap y SCSS cuando se migre a Odoo 17 Website.
