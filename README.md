# Verificador de Horarios Académicos (React Version)

Una aplicación de escritorio moderna para la gestión y verificación de la programación académica del Departamento de Matemáticas de la Universidad Externado de Colombia, construida con tecnologías web.

-----

## 🛠️ Tecnologías Utilizadas

  - **React**: Para construir la interfaz de usuario interactiva.
  - **Vite**: Como herramienta de desarrollo y empaquetado ultra-rápida para el entorno web.
  - **Electron**: Para empaquetar la aplicación de React como un ejecutable de escritorio nativo (`.exe` para Windows).
  - **SheetJS (xlsx)**: Para leer y procesar los datos de los archivos de Excel directamente en JavaScript.
  - **Tailwind CSS / CSS Modules**: (Sugerencia) Para un estilizado rápido y moderno.

-----

## ✨ Características

### 📂 Carga y Procesamiento de Datos

  - **Carga de Archivos**: Soporte para cargar archivos Excel (`.xlsx`, `.xls`) mediante un botón de selección o **arrastrando y soltando (Drag-and-Drop)** el archivo en la ventana de la aplicación.
  - **Procesamiento en el Cliente**: Toda la lógica de lectura y procesamiento del archivo se ejecuta directamente en la aplicación, sin necesidad de un backend o conexión a internet.
  - **Limpieza y Validación de Datos**:
      - **Eliminación de Espacios**: Limpia automáticamente todos los espacios en blanco innecesarios en columnas críticas.
      - **Validación de Filas**: Descarta las filas que no contienen `MAC102` o `Código SAP`.
  - **Interpretación de Datos**:
      - **Identificación de Grupo**: Extrae el identificador completo del grupo a partir del código `MAC102`.
      - **Análisis de Horarios**: Interpreta el formato `HH:MM-HH:MM` para una comparación precisa.

### 🖥️ Interfaz de Usuario (UI)

  - **Interfaz Moderna**: Una UI fluida y atractiva construida con componentes de React.
  - **Estructura de Pestañas o Vistas**:
    1.  **Reporte de Conflictos**: Un listado claro de los solapamientos encontrados, agrupados por semestre y grupo.
    2.  **Visualizador de Horarios**: Una cuadrícula gráfica e interactiva para cada grupo, con asignaturas codificadas por colores.
  - **Navegación Fluida**: Scroll nativo y optimizado dentro de las vistas de horarios.

-----

## 🚀 Cómo Empezar

### Requisitos Previos

  - [Node.js](https://nodejs.org/) (versión 18 o superior recomendada)
  - `npm` o `yarn`

### 1\. Instalación

Clona este repositorio en tu máquina local e instala las dependencias:

```bash
git clone https://github.com/JhonBedoyaUE/schedule_validator_depmat_uec.git
cd schedule_validator_depmat_uec
npm install
```

### 2\. Ejecutar en Modo Desarrollo (con Vite)

Para lanzar la aplicación en un navegador web y aprovechar el *hot-reloading* mientras desarrollas:

```bash
npm run dev
```

Esto abrirá la aplicación en `http://localhost:5173` (o un puerto similar). En este modo, las funcionalidades de Electron (como el acceso directo al sistema de archivos) no estarán disponibles, pero es ideal para desarrollar la interfaz de React.

-----

## 📦 Compilar como Aplicación de Escritorio (.exe)

Para empaquetar tu aplicación en un archivo `.exe` para Windows, necesitarás `electron-builder`.

### 1\. Configuración (si aún no está hecha)

Asegúrate de que tu `package.json` tenga los scripts necesarios para construir la aplicación:

```json
"scripts": {
  "dev": "vite",
  "build": "vite build",
  "electron:start": "electron .",
  "dist": "npm run build && electron-builder"
}
```

### 2\. Compilar

Ejecuta el siguiente comando:

```bash
npm run dist
```

Este comando primero construirá la versión de producción de tu aplicación de React con Vite (`npm run build`) y luego `electron-builder` la empaquetará. Al finalizar, encontrarás el instalador `.exe` dentro de una nueva carpeta llamada `dist` o `release`.

-----

## 🌐 Despliegue en GitHub Pages (Versión Demo)

**Importante**: GitHub Pages es una plataforma para alojar **sitios web estáticos**. No puede ejecutar una aplicación de Electron ni acceder a los archivos locales de un usuario directamente por razones de seguridad.

Sin embargo, puedes desplegar la parte de **React** como una **demo en línea**. Esta versión no será un `.exe`, sino una página web que el usuario puede visitar. La funcionalidad de "arrastrar y soltar" se reemplazará por un botón de carga de archivos estándar (`<input type="file">`).

### 1\. Instalar `gh-pages`

```bash
npm install gh-pages --save-dev
```

### 2\. Configurar `package.json`

Añade las siguientes propiedades a tu `package.json`:

```json
{
  "homepage": "https://JhonBedoyaUE.github.io/schedule_validator_depmat_uec",
  "scripts": {
    // ... tus otros scripts
    "predeploy": "npm run build",
    "deploy": "gh-pages -d dist"
  }
}
```

  - El script `deploy` publicará el contenido de la carpeta `dist` (generada por `npm run build`) en la rama `gh-pages` de tu repositorio.

### 3\. Desplegar

Ejecuta el comando:

```bash
npm run deploy
```

### 4\. Configurar Repositorio en GitHub

1.  Ve a tu repositorio en GitHub.
2.  Haz clic en **Settings** \> **Pages**.
3.  En la sección "Build and deployment", asegúrate de que la fuente (**Source**) esté configurada como **Deploy from a branch**.
4.  Selecciona la rama `gh-pages` y la carpeta `/(root)`.
5.  Guarda los cambios.

Después de unos minutos, tu aplicación estará disponible en la URL que especificaste en el campo `homepage`.