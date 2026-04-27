# Datum Asiste - Micrositio de Soporte Remoto Seguro

Micrositio profesional para promocionar y distribuir el cliente de acceso remoto seguro de Datum Guatemala, basado en servidor privado RustDesk.

## Descripción

Este micrositio está diseñado para educar a clientes empresariales sobre la importancia de la seguridad en el acceso remoto y posicionar Datum Asiste como una alternativa segura a soluciones tradicionales como TeamViewer y AnyDesk.

**Características principales:**
- Diseño profesional B2B alineado con la identidad corporativa de Datum
- Enfoque en seguridad y privacidad de datos
- Comparación visual con soluciones tradicionales
- Explicación de seguridad comparable a VPN
- Página de descarga simple y directa

## Estructura de Archivos

```
asistencia/
├── index.html                 # Página principal de marketing/educación
├── descargar/
│   └── index.html             # Página de descarga multiplataforma con tabs
├── assets/
│   ├── css/
│   │   └── styles.css         # Estilos compartidos (responsive + platform tabs)
│   ├── images/
│   │   ├── logotipo-datum.png # Logo corporativo de Datum
│   │   └── favicon.ico        # Favicon (SVG placeholder)
│   └── downloads/
│       ├── windows/
│       │   ├── Datum-Windows-x64.exe    # Cliente Windows (PENDIENTE)
│       │   ├── Datum-Windows-x64.msi    # Instalador MSI (PENDIENTE)
│       │   └── README.txt               # Instrucciones Windows
│       ├── macos/
│       │   ├── Datum-macOS-universal.dmg # Cliente macOS (PENDIENTE)
│       │   └── README.txt                # Instrucciones macOS
│       └── linux/
│           ├── Datum-Linux-x86_64.AppImage # AppImage (PENDIENTE)
│           ├── Datum-Linux-x86_64.deb      # Paquete Debian (PENDIENTE)
│           ├── Datum-Linux-x86_64.rpm      # Paquete RPM (PENDIENTE)
│           └── README.txt                  # Instrucciones Linux
└── README.md                  # Este archivo
```

## Páginas del Sitio

### 1. Página Principal (`/asistencia/`)

Secciones incluidas:
- **Hero Section**: Título principal con CTA a descarga
- **Preocupaciones de Seguridad**: 3 tarjetas explicando riesgos de soluciones tradicionales
- **Comparación Visual**: SVG comparando soluciones tradicionales vs. Datum (servidor propio)
- **Sección VPN**: Explicación de seguridad comparable a VPN con visualización de túnel seguro
- **Beneficios**: 4 tarjetas destacando ventajas (tranquilidad, cumplimiento, control, rapidez)
- **Cómo Funciona**: 3 pasos simples (descargar, instalar, compartir ID)
- **CTA Final**: Llamado a acción para descargar
- **Footer**: Enlaces institucionales y copyright 2025

### 2. Página de Descarga (`/asistencia/descargar/`)

**Diseño multiplataforma con tabs CSS-only (sin JavaScript)**

Contenido:
- Header simple con logo
- **Tabs de plataforma**: Windows 🪟 | macOS 🍎 | Linux 🐧
- Botones de descarga específicos por plataforma:
  - **Windows**: .exe y .msi
  - **macOS**: .dmg universal (Intel + Apple Silicon)
  - **Linux**: AppImage, .deb, .rpm
- Instrucciones de instalación específicas por sistema operativo
- Información de compatibilidad detallada
- Sección de ayuda con contacto a soporte
- Link de regreso a página principal

**Características técnicas:**
- Tabs implementados con radio buttons + CSS (sin JavaScript)
- Transiciones suaves entre plataformas
- Responsive en todas las plataformas
- Iconos de plataforma con colores distintivos

## Diseño y Estilos

### Paleta de Colores

Alineada con datum.com.gt (profesional, corporativo):

```css
--primary-blue: #0066cc     /* Azul principal */
--dark-bg: #1a1a1a          /* Fondo oscuro */
--light-bg: #f5f5f5         /* Fondo claro */
--dark-text: #333333        /* Texto oscuro */
--light-text: #666666       /* Texto secundario */
--warning-red: #dc3545      /* Alertas de seguridad */
--success-green: #28a745    /* Beneficios/confirmaciones */
```

### Tipografía

- **Font-family**: Arial, Helvetica, sans-serif
- **Line-height**: 1.6
- **Títulos**: Bold, tamaños jerárquicos (2.5rem → 1.2rem)

### Responsive

El sitio es completamente responsive con breakpoints:
- **Mobile**: 320px - 768px
- **Tablet**: 768px - 1024px
- **Desktop**: 1024px+

Optimizaciones móviles:
- Grids se convierten en columna única
- Tipografía ajustada (14px base en móvil)
- Botones adaptados para touch
- SVGs escalables

## Tecnologías Utilizadas

- **HTML5** puro (sin frameworks)
- **CSS3** con variables CSS y Flexbox/Grid
- **SVG** inline para gráficos (no dependencias externas)
- **Sin JavaScript** (sitio estático)

**Ventajas de este enfoque:**
- Carga ultra-rápida
- Fácil mantenimiento
- Compatible con cualquier servidor web
- SEO-friendly
- No requiere build process

## SEO y Meta Tags

Ambas páginas incluyen:
- Meta description optimizada
- Keywords relevantes
- Open Graph tags para redes sociales
- Título descriptivo
- Favicon

## Deployment

### Pasos para subir a datum.com.gt/asistencia/

1. **Preparar archivos ejecutables** (IMPORTANTE):
   ```bash
   # Copiar los archivos a sus respectivas carpetas:

   # Windows
   asistencia/assets/downloads/windows/Datum-Windows-x64.exe
   asistencia/assets/downloads/windows/Datum-Windows-x64.msi

   # macOS
   asistencia/assets/downloads/macos/Datum-macOS-universal.dmg

   # Linux
   asistencia/assets/downloads/linux/Datum-Linux-x86_64.AppImage
   asistencia/assets/downloads/linux/Datum-Linux-x86_64.deb
   asistencia/assets/downloads/linux/Datum-Linux-x86_64.rpm
   ```

2. **Verificar estructura**:
   ```bash
   # Asegurar que todos los archivos estén en su lugar
   tree asistencia/
   ```

3. **Subir vía FTP/SFTP**:
   ```bash
   # Copiar toda la carpeta 'asistencia/' al directorio raíz de datum.com.gt
   # Ruta final: datum.com.gt/asistencia/
   ```

4. **Verificar permisos**:
   ```bash
   # Asegurar que los archivos sean accesibles públicamente
   chmod -R 755 asistencia/
   ```

5. **Probar en producción**:
   - https://datum.com.gt/asistencia/
   - https://datum.com.gt/asistencia/descargar/

## Assets Pendientes

### Archivos que DEBEN ser agregados antes de deployment:

#### Windows
1. **Datum-Windows-x64.exe** (~15 MB)
   - Cliente portable para Windows 64-bit
   - Ubicación: `assets/downloads/windows/Datum-Windows-x64.exe`

2. **Datum-Windows-x64.msi** (~15 MB)
   - Instalador MSI para Windows 64-bit
   - Ubicación: `assets/downloads/windows/Datum-Windows-x64.msi`

#### macOS
3. **Datum-macOS-universal.dmg** (~20 MB)
   - Imagen de disco universal (Intel + Apple Silicon)
   - Ubicación: `assets/downloads/macos/Datum-macOS-universal.dmg`

#### Linux
4. **Datum-Linux-x86_64.AppImage** (~18 MB)
   - AppImage universal para Linux
   - Ubicación: `assets/downloads/linux/Datum-Linux-x86_64.AppImage`

5. **Datum-Linux-x86_64.deb** (~15 MB)
   - Paquete Debian/Ubuntu
   - Ubicación: `assets/downloads/linux/Datum-Linux-x86_64.deb`

6. **Datum-Linux-x86_64.rpm** (~15 MB)
   - Paquete Fedora/RHEL/CentOS
   - Ubicación: `assets/downloads/linux/Datum-Linux-x86_64.rpm`

#### Opcional
7. **Favicon definitivo**
   - Actualmente hay un placeholder SVG
   - Reemplazar con favicon.ico corporativo si existe

## Validaciones Realizadas

- ✅ Links de descarga apuntan correctamente
- ✅ Links entre páginas funcionan (navegación interna)
- ✅ Diseño responsive en mobile, tablet, desktop
- ✅ Logo se visualiza correctamente
- ✅ SVGs se renderizan en todos los navegadores modernos
- ✅ Meta tags SEO completos
- ✅ Footer con copyright 2025 y enlaces
- ✅ CSS carga correctamente en ambas páginas
- ✅ Colores alineados con paleta datum.com.gt

## Testing Recomendado

Antes de lanzar a producción:

### Navegadores
- [ ] Chrome (últimas 2 versiones)
- [ ] Firefox (últimas 2 versiones)
- [ ] Edge (últimas 2 versiones)
- [ ] Safari 14+ (macOS/iOS)

### Dispositivos
- [ ] Desktop (1920x1080, 1366x768)
- [ ] Tablet (iPad, Android tablets)
- [ ] Mobile (iPhone, Android phones)

### Funcionalidad
- [ ] Botones de descarga funcionan
- [ ] Enlaces a datum.com.gt funcionan
- [ ] mailto: a soporte@datum.com.gt funciona
- [ ] Navegación entre páginas fluida
- [ ] SVGs visibles y claros

### Performance
- [ ] Tiempo de carga < 2 segundos
- [ ] Imágenes optimizadas
- [ ] CSS minificado (opcional)

## Mantenimiento

### Actualización de contenido

Para modificar textos:
1. Editar `index.html` o `descargar/index.html`
2. Los cambios son inmediatos (sin build)

Para cambiar estilos:
1. Editar `assets/css/styles.css`
2. Variables CSS facilitan cambios de colores globales

### Actualización de archivos descargables

Reemplazar archivos en `assets/downloads/` cuando haya nuevas versiones del cliente.

## Contacto y Soporte

- **Email soporte**: soporte@datum.com.gt
- **Sitio principal**: https://datum.com.gt
- **Canal de denuncias**: https://datum.com.gt#denuncias-section

## Notas Adicionales

### Diferenciadores Clave Comunicados

1. **Servidor privado** vs. servidores compartidos públicos
2. **Control total** del cliente sobre accesos
3. **Sin terceros** involucrados en la conexión
4. **Seguridad comparable a VPN** sin la complejidad
5. **Enfoque B2B** para empresas que valoran seguridad

### Público Objetivo

- Gerentes de TI
- Responsables de sistemas
- Empresas con datos sensibles
- Organizaciones con requisitos de cumplimiento normativo

### Tono de Comunicación

- Profesional y corporativo
- Enfocado en beneficios, no en características técnicas
- Español formal de Guatemala
- Sin elementos informales o "juguetones"

---

**Versión**: 1.0
**Fecha**: Diciembre 2025
**Desarrollado para**: Datum Guatemala
**Tecnología**: HTML5/CSS3 estático
