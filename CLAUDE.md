# OfertasDomoticas.com — reglas del proyecto

Web estática de domótica práctica para Latinoamérica: catálogo de productos, comparador,
comparativas "X vs Y" y guías. Se publica sola en Cloudflare Workers al hacer merge en `main`.
El dueño aprueba los cambios revisando pull requests desde el celular: escribe en español y
explica los cambios en lenguaje sencillo.

## Reglas de contenido (obligatorias)

1. **Nunca inventes datos.** Cada especificación (voltaje, protocolo, batería, carga, compatibilidad)
   debe salir de una fuente verificable: primero la web del fabricante, después tiendas o reseñas serias.
   Si no puedes confirmarla, usa `sin-confirmar` en compatibilidad u omite el campo.
2. **Nunca muestres precios exactos ni descuentos.** Solo el rango `precio`: 1 = menos de 15 USD,
   2 = 15–40 USD, 3 = más de 40 USD (orientativo).
3. **Enfoque Latinoamérica.** Indica siempre voltaje y clavija: 110–127 V (México, Centroamérica,
   Colombia, Ecuador, Venezuela) o 220 V (Perú, Chile, Argentina, Bolivia, Uruguay, Paraguay);
   Brasil 127/220 V. Si un producto tiene versiones por país, dilo en `notaLatam`.
4. **Español neutro latinoamericano.** Usa "foco o bombilla", "enchufe o tomacorriente", "celular".
   Tono práctico y honesto: también di los contras.
5. **Seguridad eléctrica.** En relés e interruptores, recomienda siempre un electricista si el lector no tiene experiencia.
6. No toques `data/tiendas.json` (códigos de afiliado), `public/ads.txt` (identificador de Google AdSense) ni la configuración de seguridad (`public/_headers`, `public/_redirects`, `wrangler.jsonc`) salvo que la tarea lo pida.

## Estilo editorial de las guías (prompt del dueño)

Las guías (`data/guias.json`) siguen el mismo estilo de los artículos originales del sitio. Escríbelas
como un experto en Ingeniería de Sistemas Inteligentes y editor senior de OfertasDomoticas: artículo SEO
técnico pero fácil de entender, pensado para ayudar al lector a decidir qué comprar.

- **Tono:** autoridad técnica en primera persona del plural ("analizamos", "revisamos", "comparamos").
  Nada de tono corporativo o robótico. **No digas "probamos" ni "en nuestras pruebas"** salvo que el dueño
  haya probado de verdad el producto: decir que se probó algo sin hacerlo es inventar datos (regla 1).
- **Expresiones prohibidas** (el build falla si aparecen): "En conclusión", "En el vertiginoso mundo",
  "Hoy en día", "En resumen".
- **Formato:** H2 (secciones) y H3 (bloques `{ "h3": … }`), listas, **negritas** en los conceptos clave
  (`**texto**`) y tablas comparativas cuando aporten (`{ "tabla": { "columnas", "filas" } }`). Recuadros:
  `{ "nota": … }` (consejo) y `{ "aviso": … }` (advertencia). Enlaces internos con `[texto](/ruta)`.
- **3 recomendaciones de producto** repartidas por el texto con `{ "oferta": "<slug del catálogo>", "motivo": … }`
  (sustituyen a los antiguos `[INSERTAR_OFERTA: …]`; enlazan a la ficha, donde están los enlaces de tienda).
  Exactamente 3: el build lo comprueba. Si falta el producto adecuado, primero añade su ficha al catálogo.
- **Estructura obligatoria:**
  1. `titulo` (H1) atractivo con el año si aplica; `tituloCorto` ≤ 60 caracteres; `descripcion` ≤ 155.
  2. `intro`: directa al punto — el problema del lector y cómo la domótica lo resuelve.
  3. `secciones`: 2–3 H2 de desarrollo técnico (cómo funciona por debajo: protocolos Zigbee / Matter / WiFi /
     Thread, topologías de red, latencia, lógica de automatización) + las secciones prácticas para Latinoamérica.
  4. `ventajas` y `desventajas`: honestas; si algo satura la red o tiene riesgos de seguridad, dilo.
  5. `faq`: al menos 3 preguntas con respuestas cortas y directas (salen como fragmento enriquecido en Google).
  6. `veredicto`: `perfiles` (qué perfil de lector debería comprar qué producto del catálogo) y `alternativa`.
  7. `fuentes`: todas las fuentes usadas.
- Las reglas de contenido de arriba siguen mandando: cada dato técnico con su fuente, sin precios exactos.

## Dónde va cada cosa

- `data/productos.json` — catálogo. Copia la estructura de un producto de la misma categoría.
  Campo opcional `preguntas`: lista de `{ "p", "r", "fuente": { "texto", "url" } }` con preguntas propias del producto
  (3–5), sacadas de la web o el manual del fabricante; la ficha las muestra con sus fuentes y como datos para Google.
  El build falla si una pregunta no tiene fuente `https://`. Lo que no se pueda confirmar no se escribe.
  Campo opcional `descatalogado`: `{ "fecha", "texto", "sustituto" }` cuando el fabricante deja de venderlo. La ficha
  sigue publicada con un aviso y un enlace al sustituto, y sale de las páginas por país. El build falla si una guía,
  comparativa (veredicto), guía de compra, la portada o el comparador lo recomiendan: usa el sustituto.
  Campo opcional `clavijas` (por ejemplo `["L"]`): solo para productos que se venden con **una sola clavija**. Así la
  ficha, «Tu país», el comparador y las páginas por país dicen «Otra clavija» en los países que no la usan.
  Las secciones "¿Funciona en tu país?" y "Qué necesitas para usarlo" de la ficha salen solas de los datos.
  Compatibilidad permitida: `si`, `no`, `via-hub`, `via-matter`, `parcial`, `algunos-modelos`, `sin-confirmar`.
  Categorías existentes: `enchufe`, `bombilla`, `sensor`, `hub`, `interruptor`. Para crear una categoría
  nueva también hay que añadir en `scripts/catalogo.js` sus filas (`FILAS_CATEGORIA`), su icono (`ICONOS`)
  y su dibujo (`ILUSTRACIONES`), y su color en `public/assets/catalogo.css` (`--c-<categoría>` y `.k-<categoría>`).
  El build falla si faltan las filas, el icono o el dibujo.
- `data/guias.json` — guías prácticas (`/articulos-editoriales/<slug>`), con la estructura del estilo editorial
  de arriba. Las genera `scripts/guias.js`, que valida longitudes, las 3 recomendaciones y las expresiones prohibidas.
- `data/comparativas.json` — artículos "X vs Y". Cada uno: `slug`, `titulo`, `tituloCorto`, `descripcion`,
  `actualizado` (AAAA-MM-DD), `productos` (2–4 slugs que existan en el catálogo), `intro`, `secciones`,
  `veredicto` (perfil → producto del catálogo → motivo) y `faq`. Unas 900–1300 palabras.
  `tituloCorto` se usa como título para Google: máximo 60 caracteres. `descripcion`: máximo 155 caracteres
  (el build falla si se pasan, igual que en las guías).
  Enlaces internos: escribe la dirección exacta (`/productos/`, `/comparativas/` y `/articulos-editoriales/`
  con barra final; el resto sin `.html`). El build falla si un enlace interno no lleva a una página que existe.
  Los enlaces al comparador se escriben `/comparar#p=slug1,slug2` (con `#`, no con `?`).
  En `intro`, `secciones`, `veredicto` y `faq` se puede usar `**negrita**` y `[texto](/ruta)`, como en las guías.
  El build falla si queda formato sin convertir en cualquier página (se vería tal cual en la web).
- `data/mejores.json` — guías de compra por red eléctrica (`/mejores/<slug>`, por ejemplo "Mejores enchufes
  inteligentes para 110 V"). Las genera `scripts/mejores.js`. Cada página tiene `categoria`, `red` (`110` o `220`),
  intro, `seleccion` (perfil → producto del catálogo → motivo), secciones y `faq`; la tabla con todos los modelos que
  sirven en esa red y la lista de los que no salen solas del catálogo. El build falla si un producto elegido no existe,
  no es de esa categoría o no sirve en esa red. Cada dato de los motivos tiene que estar ya en la ficha del producto.
  Al añadir un producto de enchufe o foco, revisa si merece entrar en la selección de su red y cambia `actualizado`.
- `scripts/paises.js` — páginas por país (`/paises/<país>`): red eléctrica, clavijas y qué productos del catálogo
  funcionan allí. Salen de `PAISES` (`scripts/catalogo.js`, datos de WorldStandards y Silicon Labs) y de
  `voltajes` / `voltaje` de cada producto, así que se actualizan solas al añadir productos. Lo propio de cada país
  (aduana, tienda Amazon local y sello de seguridad) está en `LOCAL` de `scripts/paises.js`, siempre con fuente
  oficial. **No pongas cifras de impuestos ni cupos de courier:** cambian a menudo; se enlaza a la aduana.
- `scripts/paginas.js` — aviso legal, privacidad, nosotros, contacto y 404 (textos fijos).
- `public/analytics.js` — aviso de cookies: Google Analytics solo se carga si el visitante acepta. No añadas
  etiquetas de Google Analytics directamente en las páginas.
- `scripts/portada.js` — la selección destacada de la portada (no hace falta tocarla cada semana).
- Comparador (`/comparar`): las "comparaciones frecuentes" están en `PRESETS_COMPARADOR` de `scripts/catalogo.js`
  (el build comprueba que los productos existan); lo dibuja `public/assets/comparar.js` con los datos que
  genera el build en `public/data/productos.json`. Si una comparativa escrita incluye los productos elegidos,
  el comparador la enlaza solo.
- `docs/plan-contenido.md` — lista de temas pendientes.

## Diseño (sistema "Vitrina Obsidian")

- Una sola hoja de estilos para todo el sitio: `public/assets/catalogo.css`. Claro = blanco sobre blanco
  (capas separadas por sombra); oscuro = negro sobre negro (borde de 1 px tenue). 90 % neutro y **un solo
  acento azul**; verde, ámbar y rojo solo para estados (compatible / atención / no compatible), nunca para decorar.
- Letras: Sora (títulos y cifras), IBM Plex Sans (texto) e IBM Plex Mono (datos en filas), desde Google Fonts.
- Iconos con `icono('nombre')` y dibujos de producto con `ilustracion('<categoría>')` (los dos en
  `scripts/catalogo.js`). **Sin emojis** como iconos y **sin fotos** de fabricantes.
- Piezas reutilizables: `tarjetaProducto()`, `fila()` (lista agrupada), `pila()` (miniaturas) y `estado()`.
- **Sin estilos ni scripts en línea** (atributos `style`, `<style>`, `onclick`…): la CSP de `public/_headers`
  los bloquea. Los comportamientos van en archivos de `public/assets/`.
- El contenido nuevo (productos, comparativas, guías) no necesita tocar el diseño: la plantilla lo aplica sola.
- **Tu país** (`public/assets/pais.js`): el visitante elige su país (se guarda solo en su navegador) y cada
  tarjeta y ficha dice si el producto funciona con su red. Sale de `voltajes` y `voltaje` de cada producto:
  rellénalos bien (dos voltajes + "Según versión…" = hay versiones por país; dos voltajes con un rango como
  "100–240 V" = sirve en todas; sin `voltajes` = va a pilas o por USB). La lista de países está en `PAISES`
  de `scripts/catalogo.js` (única fuente).
- Las páginas antiguas escritas a mano (`<body class="legado">`) reciben la cabecera y el pie actuales en cada
  build (`scripts/legado.js`); al reescribirlas con `data/guias.json` dejan de necesitarlo.

## Gestor de paquetes: pnpm

- Usa siempre **pnpm**, nunca npm ni npx: `pnpm run build`, `pnpm install`, `pnpm dlx` (en vez de `npx`),
  `pnpm audit`. También en la documentación y en las instrucciones que escribas.

## Antes de abrir un pull request

1. `pnpm run build` debe terminar sin errores (valida datos, slugs y compatibilidades).
2. Un pull request por tarea, en una rama `contenido/AAAA-MM-DD-tema`.
3. En la descripción del pull request: qué se añadió, en lenguaje sencillo; la lista de **fuentes**
   usadas para cada producto o dato; y qué conviene revisar.
4. Marca el tema como hecho en `docs/plan-contenido.md` dentro del mismo pull request.
5. **Sin firmas automáticas.** El repositorio es público: no añadas líneas `Co-Authored-By:`, `Claude-Session:`
   ni enlaces a sesiones de Claude en los commits, en la descripción del pull request ni en ningún archivo.
   `.claude/settings.json` (`attribution`) las apaga también en la tarea programada de la nube: no lo borres.
