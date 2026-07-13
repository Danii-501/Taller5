# Portal Educativo — Universidad San Francisco de Quito (Proyecto de ejemplo)

Página web educativa con **PHP + CSS**, temática elegante (azul marino y dorado), con secciones de contenido educativo y un **formulario de registro funcional** que guarda los datos en un archivo `data/registros.csv`.

## 📁 Estructura del proyecto

```
usfq-edu/
├── index.php              → Página principal (contenidos educativos)
├── registro.php           → Formulario de registro (con validación PHP)
├── css/
│   └── style.css          → Estilos de todo el sitio
├── includes/
│   ├── header.php         → Encabezado y menú de navegación (reutilizable)
│   └── footer.php         → Pie de página (reutilizable)
└── data/
    └── registros.csv      → Aquí se guardan automáticamente los registros
```

## ▶️ Cómo ejecutarlo en Visual Studio Code

Este proyecto usa PHP, por lo que **no basta con abrir el `index.php` con "Live Server"** (ese solo sirve HTML). Necesitas un servidor PHP. Dos opciones:

### Opción 1 — Servidor incorporado de PHP (más simple)
1. Instala PHP en tu computador si no lo tienes: https://www.php.net/downloads
2. Abre la carpeta `usfq-edu` en VS Code.
3. Abre una terminal en VS Code (`Ctrl + Ñ` o `Terminal → Nueva Terminal`).
4. Ejecuta:
   ```
   php -S localhost:8000
   ```
5. Abre tu navegador en: `http://localhost:8000`

### Opción 2 — XAMPP / WAMP / Laragon
1. Copia la carpeta `usfq-edu` dentro de `htdocs` (XAMPP) o `www` (WAMP/Laragon).
2. Inicia Apache desde el panel de control de XAMPP/WAMP.
3. Abre en el navegador: `http://localhost/usfq-edu/`

### Extensión recomendada en VS Code
- **PHP Intelephense** (autocompletado y resaltado de errores PHP).
- **PHP Server** o simplemente la terminal integrada con el comando `php -S`.

## ✅ Funcionalidad del registro
- Valida que los campos no estén vacíos.
- Valida formato de correo, cédula (10 dígitos) y teléfono.
- Si todo es correcto, guarda el registro en `data/registros.csv` (se crea automáticamente).
- Muestra mensajes de éxito o error directamente en la página.

## 🎨 Personalización
- Colores, tipografía y estilos: editar `css/style.css` (variables al inicio del archivo, sección `:root`).
- Menú y logo: editar `includes/header.php`.
- Contenidos (tarjetas de cursos): editar `index.php`.

## 🔒 Nota
Este es un proyecto **educativo/demostrativo**. Para producción real se recomienda:
- Guardar los registros en una base de datos (MySQL) en lugar de un CSV.
- Agregar protección CSRF y captcha al formulario.
- Usar HTTPS y validar/depurar datos con mayor rigurosidad.
