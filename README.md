# React + Tailwind CSS Starter Template

Plantilla pre-configurada con React, Vite y Tailwind CSS v3. Todas las dependencias están probadas y funcionando correctamente para evitar problemas de compatibilidad.

## 🚀 Inicio Rápido

### Clonar SIN historial Git (Recomendado)

```bash
# Opción 1: Clonar sin carpeta .git
git clone --depth 1 --single-branch https://github.com/hdpklm/ReactBase.git nuevo-proyecto
cd nuevo-proyecto
rm -rf .git

# Opción 2: Descargar como ZIP desde GitHub
# Ve al repositorio → Code → Download ZIP
```

### Clonar normal y eliminar .git

```bash
git clone https://github.com/hdpklm/ReactBase.git nuevo-proyecto
cd nuevo-proyecto
rm -rf .git  # Windows: rmdir /s /q .git
```

## ⚠️ IMPORTANTE

**SIEMPRE elimina la carpeta `.git` antes de hacer tu primer commit.** Este template se reutiliza para múltiples proyectos y no debe mantener el historial del repositorio original.

```bash
# Después de clonar, inicializa tu propio repositorio
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/{tu-usuario}/{tu-nuevo-proyecto}.git
git push -u origin main
```

## 📦 Paquetes Instalados

### Dependencias Principales
- **react**: 19.1.1
- **react-dom**: 19.1.1
- **lucide-react**: 0.537.0 (iconos)

### Dependencias de Desarrollo
- **@vitejs/plugin-react**: 4.7.0
- **vite**: 7.1.0
- **tailwindcss**: 3.x.x (v3 específicamente)
- **postcss**: 8.5.6
- **autoprefixer**: 10.4.21
- **eslint**: 9.32.0
- **eslint-plugin-react-hooks**: 5.2.0
- **eslint-plugin-react-refresh**: 0.4.20

## 🛠️ Instalación

```bash
# Instalar dependencias con pnpm (recomendado)
pnpm install
```

## 🏃‍♂️ Ejecutar el Proyecto

```bash
# Con pnpm
pnpm dev
```

## 📁 Estructura del Proyecto

```
├── node_modules/
├── public/
├── src/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css       # Contiene directivas de Tailwind
│   └── main.jsx
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── postcss.config.js   # Configuración de PostCSS
├── tailwind.config.js  # Configuración de Tailwind
└── vite.config.js
```

## 🎨 Tailwind CSS

Este proyecto usa **Tailwind CSS v3** con la configuración estándar:

```css
/* src/index.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## 📝 Scripts Disponibles

```json
{
  "dev": "vite",
  "build": "vite build",
  "preview": "vite preview",
  "lint": "eslint ."
}
```

## 💡 Tips de Uso

1. **Para nuevos componentes**: Crea archivos `.jsx` en `src/components/`
2. **Estilos con Tailwind**: Usa clases directamente en `className`
3. **Iconos**: Importa desde `lucide-react`
   ```jsx
   import { Home, Settings } from 'lucide-react';
   ```

## 🔧 Configuración Personalizada

### Modificar colores/tema de Tailwind

Edita `tailwind.config.js`:

```js
export default {
  content: ["./index.html", "./src/**/*.{js,jsx}"],
  theme: {
    extend: {
      colors: {
        // Tus colores personalizados
      }
    },
  },
  plugins: [],
}
```

## 📌 Notas

- **Versión de Node**: Requiere Node.js 14.0+
- **Package Manager**: Recomendado pnpm para mejor rendimiento
- **Tailwind v3**: Se usa v3 por estabilidad. v4 tiene cambios breaking
- **Vite**: Configurado para desarrollo rápido con HMR

## 🤝 Contribuciones

Este es un template base. Clónalo, úsalo y modifícalo según tus necesidades.

## 📄 Licencia

MIT - Úsalo libremente para proyectos personales o comerciales.

---

**Creado para desarrollo rápido sin dolores de cabeza 🚀**