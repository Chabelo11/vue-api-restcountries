# 🌍 Explorador de Países — Vue 3 + REST Countries API

Proyecto académico que consume la API REST Countries usando Vue 3, Vite y conceptos clave del framework.

## ✅ Características implementadas

- `fetch()` dentro de `onMounted()` para consumir la API
- `ref()` para variables reactivas (`paises`, `cargando`, `error`)
- `v-for` para renderizar la lista de países
- `v-if / v-else-if / v-else` para estados de carga, error y sin resultados
- `v-model` en campo de búsqueda y selector de región
- `v-bind` (`:src`, `:alt`, `:key`, `:value`) para enlace dinámico de atributos
- Manejo de errores con `try / catch`
- Diseño responsivo con tema oscuro

## 🚀 Instalación y desarrollo local

```bash
# 1. Instalar dependencias
npm install

# 2. Servidor de desarrollo
npm run dev

# 3. Build para producción
npm run build
```

## 📦 Publicación en GitHub Pages

```bash
# 1. Build
npm run build

# 2. Publicar carpeta dist
# Opción A — usando gh-pages
npm install -D gh-pages
npx gh-pages -d dist

# Opción B — subir manualmente la carpeta dist como rama gh-pages
```

> ⚠️ Asegúrate de que `vite.config.js` tenga `base: '/vue-api-restcountries/'`
> para que los assets carguen correctamente en GitHub Pages.

## 🔗 API utilizada

```
https://restcountries.com/v3.1/all?fields=name,flags,capital,region,subregion,population,languages,currencies
```

## 📁 Estructura del proyecto

```
vue-api-restcountries/
├── index.html
├── vite.config.js
├── package.json
├── README.md
└── src/
    ├── main.js
    ├── style.css
    ├── App.vue              ← Lógica principal + directivas Vue
    └── components/
        └── CountryCard.vue  ← Componente reutilizable de tarjeta
```
