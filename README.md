# Ximena Grace — sitio personal

Sitio estático de una sola página para Ximena Grace. Presenta su perfil,
las secciones **Sobre mí**, **Servicios** y **Contacto**, y el contacto por
WhatsApp. Es contenido para personas adultas (18+).

## Cómo está hecho

- `index.html` es el único archivo: incluye el marcado, los estilos y el
  JavaScript en el mismo documento, sin dependencias ni paso de compilación.
- Selector de idioma con seis opciones: español, inglés, alemán, francés,
  portugués y chino. Los textos traducibles están marcados con `data-i18n`.
- Diseño responsivo pensado para abrirse bien en el teléfono.

## Probarlo localmente

No necesita instalar nada:

```bash
python3 -m http.server 8000
```

y abrir <http://localhost:8000>. También se puede abrir `index.html`
directamente en el navegador.

## Mantenimiento

- Al cambiar un texto en español, actualizar la misma clave `data-i18n` en
  los otros cinco idiomas para que el selector no muestre textos viejos.
- Antes de publicar, revisar en móvil que los botones de idioma y el enlace
  de WhatsApp sigan siendo fáciles de tocar.
- Mantener visible el aviso 18+ y no publicar datos personales nuevos sin
  confirmación de la dueña del sitio.
