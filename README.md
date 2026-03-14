# Magistral — Simulador de Ascenso de Escala Magisterial

Plataforma web de simulacros para la **Prueba Única Nacional de Ascenso de Escala Magisterial** del MINEDU Perú.

## 🚀 Ver en línea
Una vez subido a GitHub Pages, la URL será:
```
https://TU-USUARIO.github.io/simulador-ascenso/
```

## ✨ Funcionalidades incluidas

- **Landing page** con 3 planes de suscripción (Básico, Intermedio, Completo)
- **Login con DNI y contraseña**
- **Registro de nuevos usuarios**
- **Dashboard personal** con métricas y historial
- **Simulacro completo** con 10 preguntas reales, temporizador de 3 horas
- **Pantalla de resultados** con puntaje, estadísticas y revisión de respuestas
- Diseño **minimalista y responsive** (funciona en celular y computadora)

## 📁 Estructura del proyecto

```
simulador-ascenso/
├── index.html      ← Todo el proyecto en un solo archivo
└── README.md       ← Este archivo
```

## 🛠️ Cómo subir a GitHub Pages (paso a paso)

### Paso 1: Crear cuenta en GitHub
1. Ve a [github.com](https://github.com) y crea una cuenta gratuita

### Paso 2: Crear repositorio
1. Haz clic en el botón verde **"New"**
2. Nombre del repositorio: `simulador-ascenso`
3. Déjalo en **Public**
4. Haz clic en **"Create repository"**

### Paso 3: Subir los archivos
1. En tu repositorio recién creado, haz clic en **"uploading an existing file"**
2. Arrastra el archivo `index.html` y el `README.md`
3. Haz clic en **"Commit changes"**

### Paso 4: Activar GitHub Pages
1. Ve a **Settings** (en tu repositorio)
2. En el menú izquierdo busca **"Pages"**
3. En "Source" selecciona **"Deploy from a branch"**
4. En "Branch" selecciona **"main"** y carpeta **"/ (root)"**
5. Haz clic en **"Save"**

¡Listo! En 2-3 minutos tu página estará en línea.

## 📝 Notas para el desarrollador

- Este es un prototipo frontend (sin base de datos real)
- Para producción real se recomienda integrar **Supabase** (autenticación + BD)
- Para pagos en Perú: integrar **Culqi** o **Izipay**
- El banco de preguntas está en el array `PREGUNTAS` dentro del HTML

## 📞 Soporte
Desarrollado con Claude (Anthropic) · 2025
