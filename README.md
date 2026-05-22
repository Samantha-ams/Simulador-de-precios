# Simulador de precios

Aplicacion web para cargar archivos CSV, mapear columnas de productos y simular escenarios de precio con base en elasticidad, unidades, costos e ingresos.

## App publicada

GitHub Pages: https://samantha-ams.github.io/Simulador-de-precios/

## Funciones principales

- Carga de archivos CSV.
- Mapeo de columnas requeridas y opcionales.
- Simulacion de escenarios de precio.
- Recomendaciones para subir, bajar, mantener o no recomendar cambios de precio.
- Descarga de conclusion ejecutiva en archivo `.txt`.

## Ejecutar localmente

**Requisito:** Node.js

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Despliegue

El proyecto incluye un workflow de GitHub Actions que publica automaticamente la app en GitHub Pages cuando hay cambios en la rama `main`.
