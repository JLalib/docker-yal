# Docker YAL 🔗

YAL es un hub de enlaces simple, minimalista y totalmente personalizable para mostrar y organizar enlaces con búsqueda integrada. Es un binario Go ultra-ligero que genera un sitio estático para alojar tu colección de enlaces con branding personalizado, ideal para startups, equipos, proyectos o uso personal en un homelab.

## 🚀 Características Principales

- **Búsqueda Integrada:** Búsqueda full-text en tiempo real e instantánea.
- **Branding Personalizado:** Control total sobre logo, colores, título, mascota y favicon.
- **Iconos Customizables:** Soporte para iconos locales o remotos (PNG, JPG, SVG).
- **Diseño Responsive:** Optimizado para desktop, tablet y móvil.
- **Ultra Ligero:** Binario compilado en Go, consume menos de 100MB de RAM.
- **Accesibilidad:** Cumple con estándares WCAG y es compatible con screen readers.
- **Sitio Estático:** Genera HTML en el arranque para un rendimiento máximo.

## 🛠️ Requisitos del Sistema

- **Hardware:** Compatible con cualquier servidor, VPS económico o Raspberry Pi.
- **RAM:** 50-100 MB (extremadamente eficiente).
- **Almacenamiento:** 50 MB a 1 GB según la cantidad de imágenes.
- **Puerto:** 2024 (configurable).
- **Software:** Docker y Docker Compose instalados.

## 📦 Instalación con Docker Compose

### 1. Crear estructura de carpetas
Para poder personalizar los enlaces e imágenes, crea la siguiente estructura en tu servidor:
```bash
mkdir -p yal/{config,icons,images}
cd yal
```

### 2. Crear el archivo `docker-compose.yml`
Copia el contenido del archivo `docker-compose.yml` incluido en este repositorio.

### 3. Desplegar el servicio
```bash
docker compose up -d
```

### 4. Acceder al Hub
Abre tu navegador y entra en: `http://localhost:2024`

## ⚙️ Configuración de Enlaces

YAL utiliza un archivo YAML para gestionar los enlaces. Crea el archivo `config/links.yaml` con la siguiente estructura:

```yaml
categories:
  - name: Trabajo
    links:
      - name: GitHub
        url: https://github.com
        icon: github
      - name: GitLab
        url: https://gitlab.com
        icon: gitlab

  - name: Desarrollo
    links:
      - name: Stack Overflow
        url: https://stackoverflow.com
        icon: stack-overflow
```

### Personalización Adicional
- **Iconos:** Coloca los archivos en la carpeta `icons/` y refiérete a ellos en el YAML por su nombre (sin extensión).
- **Imágenes:** Coloca `logo.png` y `mascot.png` en la carpeta `images/` para personalizar la identidad visual.
- **Variables de Entorno:** Puedes ajustar el título y la descripción mediante las variables `YAL_PAGE_TITLE` y `YAL_DESCRIPTION` en el `docker-compose.yml`.

## 🛡️ Gestión y Mantenimiento

- **Ver logs:** `docker logs -f yal`
- **Reiniciar cambios:** `docker compose restart yal`
- **Actualizar imagen:** `docker compose pull && docker compose up -d`
- **Estadísticas:** `docker stats yal`

---
*Basado en el tutorial de [Genbyte](https://genbyte.blogspot.com/)*
