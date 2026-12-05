# Calculadora de precio de venta al público

Herramienta web para calcular el **precio de venta** de un producto a partir de su costo, sumando gastos administrativos, utilidad e IVA, con desglose completo.

🔗 **Usar en línea:** https://damianluz.github.io/dia-2/

## Funciones

- **Costo del producto** (sin impuestos) como dato de entrada.
- **Gastos administrativos** y **utilidad** en %, con deslizador, campo numérico y valores rápidos.
- **Dos métodos de cálculo:**
  - *Sobre el costo (recargo):* `precio neto = costo × (1 + gastos) × (1 + utilidad)`
  - *Sobre el precio (margen):* `precio neto = costo ÷ (1 − gastos − utilidad)` — gastos + utilidad deben sumar menos de 100 %.
- **IVA opcional** (21 % por defecto, editable).
- **Redondeo:** al entero, a $10, a $100 o terminado en 99. La diferencia se ajusta en la utilidad.
- **Resultado en vivo:** precio final, barra de composición, tabla de desglose y KPIs (recargo total, margen y coeficiente).
- **Copiar** el precio o el desglose completo al portapapeles.
- Recuerda los últimos valores usados (`localStorage` del navegador).
- Modo claro / oscuro automático y diseño adaptable a celular.

## Cómo usarla en local

No necesita instalación ni servidor: abrí `calculadora-precio-venta.html` en cualquier navegador.

## Tecnologías

HTML, CSS y JavaScript puro (sin dependencias). Tipografía *Archivo* desde Google Fonts.

## Estructura

```
calculadora-precio-venta.html   La calculadora
index.html                      Redirige a la calculadora (página de entrada en GitHub Pages)
README.md                       Este archivo
```
