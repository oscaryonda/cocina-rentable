# Cocina con Estrategia — Calculadora de costos

Calculadora web **sin base de datos**: datos precargados editables, login con correo (cualquiera) y clave compartida.

## Requisitos

- Node.js 20+

## Uso local

```bash
cd cocina-rentable
npm install
npm run dev
```

Abre la URL que muestra Vercel (por defecto `http://localhost:5173`).

- **Correo:** cualquier correo válido
- **Clave:** `CocinaRentable2026`

Los cambios se guardan en **localStorage** del navegador (no hay historial ni nube). Cada vez que cierras el navegador por completo, la **sesión de ingreso** vuelve a pedir correo y clave.

## Despliegue en Vercel

1. Sube la carpeta `cocina-rentable` a un repositorio Git.
2. En [vercel.com](https://vercel.com), importa el repo.
3. **Root Directory:** `cocina-rentable`
4. Build: `npm run build` — Output: `dist`

## Nota de seguridad

La clave está en el código del frontend. Sirve como **acceso compartido simple**, no como seguridad empresarial. Para mayor control, más adelante se puede mover la validación a un servicio mínimo.

## Módulos

- Ingredientes, medidas, costos variables, salario mínimo, costos fijos, margen bruto y margen de contribución (misma lógica que tu Excel).
