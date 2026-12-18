# VirtualDesk (Mi Escritorio Virtual)

Aplicación web autocontenida de escritorio virtual en un único archivo [index.html](index.html), construida con HTML, CSS y JavaScript vanilla.

## Características

- **Post-its**: notas adhesivas con colores intercambiables, rotación y arrastre libre.
- **Notas / Libretas**: redimensionables, con título editable, papel rayado opcional y paleta de colores.
- **Accesos directos (Shortcuts)**: tarjetas arrastrables con favicon automático y enlace en nueva pestaña.
- **Fotos Polaroid**: permite subir imágenes locales o pegar una URL con pie de foto editable.
- **Personalización del escritorio**: texturas predefinidas (madera, corcho, cuadrícula, verde clásico, pizarra oscura, degradado suave) y selector de color sólido personalizado.
- **Persistencia local**: todo el estado del escritorio se guarda automáticamente en `localStorage` (`mi_escritorio_virtual_v1`).

## Ejecutar en local

Puedes abrir `index.html` directamente en tu navegador o iniciar un servidor local:

```bash
npm run dev
```

Luego abre `http://localhost:5173/`.

## Verificación

```bash
npm run build
```
