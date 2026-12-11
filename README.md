# Mates Campestre — Catálogo Web

Catálogo web interactivo desarrollado para **Mates Campestre**, orientado a exhibir mates artesanales, bombillas/bombillones, canastas y bolsos, termos, accesorios y combos, facilitando la consulta y el armado de pedidos por WhatsApp.

## Demo en vivo
- **Sitio publicado:** [https://matescampestre.github.io](https://matescampestre.github.io)

## Funcionalidades principales
- **Filtrado combinado:** por disponibilidad (*Ver todo*, *Entrega inmediata*, *Por encargue*, *Ofertas*), categoría principal y subcategorías desplegables (*Mates*, *Bombillas / Bombillones*, *Canastas y Bolsos*).
- **Búsqueda en tiempo real:** filtrado instantáneo por nombre, categoría o detalle del producto, con botón para limpiar la búsqueda.
- **Vista de detalle y galería:** modal con navegación entre múltiples imágenes, miniaturas y zoom interactivo.
- **Carrito de compras con WhatsApp:** agregar/quitar unidades, cálculo de subtotal y total estimado, persistencia en `localStorage` y generación automática del mensaje de pedido listo para enviar por WhatsApp.
- **Carga de catálogo desde TSV:** parseo de filas tabuladas para incorporar o actualizar productos de forma ordenada.

## Tecnologías utilizadas
- **HTML5** (estructura semántica, modales y panel lateral de carrito)
- **CSS3** (diseño responsive con CSS Grid/Flexbox, variables CSS, estados de filtro y modal/zoom)
- **JavaScript (Vanilla JS)** (filtrado dinámico, estado de carrito, `localStorage`, formateo de precios y armado de enlaces a WhatsApp)
- **Git & GitHub Pages** (control de versiones y despliegue estático)

## Estructura del proyecto
```text
├── index.html      # Estructura principal del catálogo, modal de detalle y carrito
├── catalogo.js     # Datos del catálogo, filtros, búsqueda, modal y lógica del carrito
├── styles.css      # Estilos generales, grilla responsive y componentes interactivos
└── img/            # Imágenes de productos y logotipo