# EcoRutas Colombia - Landing Page

Landing page estática para el sistema digital de optimización de rutas de recolección de residuos sólidos en municipios colombianos.

## 📁 Estructura de archivos

```
landing/
├── index.html      # Página principal
├── styles.css      # Estilos CSS
├── script.js       # JavaScript para interactividad
└── README.md       # Este archivo
```

## 🚀 Cómo usar

### Opción 1: Abrir directamente en el navegador
1. Navega a la carpeta `/app/public/landing/`
2. Abre el archivo `index.html` con tu navegador

### Opción 2: Servidor local con Python
```bash
cd /app/public/landing
python3 -m http.server 8080
```
Luego abre: http://localhost:8080

### Opción 3: Servidor local con Node.js
```bash
cd /app/public/landing
npx http-server -p 8080
```

## 📄 Secciones de la landing page

1. **Hero**: Presentación principal con estadísticas clave
2. **Problema**: Árbol del problema con efectos, causas y contexto normativo
3. **Solución**: Objetivo general y objetivos específicos del sistema
4. **Mockups**: Visualización de los módulos del sistema
5. **Beneficios**: Ventajas de implementar EcoRutas
6. **Contacto**: Formulario de contacto e información

## 🎨 Características de diseño

- **Paleta de colores**: Verdes naturales (tema ambiental)
- **Responsive**: Adaptado para móviles, tablets y escritorio
- **Animaciones**: Transiciones suaves y efectos hover
- **Accesibilidad**: Contraste adecuado y navegación clara
- **Navegación**: Menú fijo con scroll suave

## 🛠️ Tecnologías utilizadas

- HTML5 puro
- CSS3 con variables personalizadas
- JavaScript vanilla (sin frameworks)
- Google Fonts (Inter)
- SVG para iconos

## 📱 Responsive

La landing está optimizada para:
- Desktop (1920px+)
- Tablets (768px - 1024px)
- Mobile (320px - 767px)

## 🔧 Personalización

### Cambiar colores
Edita las variables CSS en `styles.css`:
```css
:root {
    --primary: #10b981;
    --primary-dark: #047857;
    --primary-light: #34d399;
    ...
}
```

### Modificar contenido
Edita el contenido directamente en `index.html`

### Ajustar animaciones
Modifica las transiciones en `styles.css` o los scripts en `script.js`

## 📧 Formulario de contacto

El formulario actualmente simula el envío (frontend only). Para conectarlo a un backend:

1. En `script.js`, busca la función de envío del formulario
2. Reemplaza el `setTimeout` con una llamada a tu API:
```javascript
// Ejemplo con fetch
fetch('/api/contacto', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ nombre, email, municipio, mensaje })
})
```

## 🌐 Despliegue

Para desplegar esta landing page:

1. **GitHub Pages**: Sube a un repo y activa GitHub Pages
2. **Netlify/Vercel**: Arrastra la carpeta al panel
3. **Servidor propio**: Copia los archivos a tu directorio web

## 📄 Licencia

© 2025 EcoRutas Colombia. Todos los derechos reservados.
