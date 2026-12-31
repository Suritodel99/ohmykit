# Cambios en la web de Oh My Kit — ronda 2

Instrucciones para la IA que genera la web. Los cambios de la primera ronda ya están aplicados. Aplica estos sobre la versión actual.

## 0. Reglas generales

- Cambia solo lo que se indica aquí. Lo demás se queda igual: diseño, colores, tipografías, animaciones y textos.
- Usa los textos propuestos **literalmente**. No los resumas, amplíes ni reescribas.
- Las únicas páginas nuevas son la de error (`404.html`) y las dos de casos del apartado 3. No añadas secciones nuevas a la portada.
- No publiques precios ni un importe mínimo. Sigue usando «sin mínimo de unidades».
- No inventes datos, frases de clientes ni resultados.
- No uses imágenes generadas ni retoques que cambien el contenido de un kit.
- Todo el texto y todos los enlaces deben estar en el HTML inicial.
- No rellenes el NIF (Número de Identificación Fiscal) ni el domicilio de los textos legales, y no quites el aviso de borrador. Se completarán a mano.

## 1. Correcciones

### 1.1 Quitar el selector de paletas

En la portada hay un punto abajo a la derecha (`#paleta-dot`) que abre el panel «Modo muestra — paletas» (`#paleta-panel`). Era una herramienta interna.

- Elimina el botón, el panel, sus estilos y su JavaScript.
- Deja como única paleta la que está activa, «Rosa empolvado».
- Si el código guarda la paleta elegida en el navegador, elimina también esa parte.

### 1.2 Menú en móvil y tableta

Ahora los enlaces del menú desaparecen por debajo de 640 px, sin nada que los sustituya. Entre 640 y unos 880 px se parten en dos líneas, igual que el logo y el botón.

- Por debajo de 900 px de ancho, sustituye los enlaces por un botón de menú.
- Al pulsarlo se muestran: Quiénes somos, Kits, Cómo trabajamos y Preguntas frecuentes.
- «Pedir propuesta» sigue siempre visible, fuera del menú.
- Ni el logo ni «Pedir propuesta» deben partirse en dos líneas. Compruébalo desde 320 px de ancho.
- El menú se cierra al elegir una opción y con la tecla Escape.
- El botón debe poder usarse con teclado y llevar `aria-label="Abrir menú"` y `aria-expanded`.
- Aplícalo a todas las páginas que llevan el menú.

### 1.3 Página de error

Ahora una dirección que no existe muestra una página en blanco. Crea `404.html` con la misma cabecera y el mismo pie que el resto, y con `<meta name="robots" content="noindex">`.

- **`<title>`:** Página no encontrada | Oh My Kit
- **`<h1>`:** Esta página no está en la caja.
- **Texto:** Puede que la hayamos movido al estrenar web. Desde aquí puedes ver qué hacemos o contarnos qué necesitas.
- **Botón principal:** Ver los kits → `/#kits`
- **Enlace secundario:** Pedir propuesta → `/#contacto`

Actívala en la configuración de Wrangler, la herramienta que publica la web en Cloudflare, dentro de `assets`:

```jsonc
"not_found_handling": "404-page"
```

La página debe responder con el código 404, no con 200.

### 1.4 Redirecciones

Las actuales solo funcionan si la dirección acaba en barra. Sustituye el contenido de `_redirects` por este:

```
/kits-para-empresas / 301
/kits-para-empresas/ / 301
/nuestros-kits/kits-para-empresas / 301
/nuestros-kits/kits-para-empresas/ / 301
/kits-personalizados / 301
/kits-personalizados/ / 301
/nuestros-kits/kits-personalizados / 301
/nuestros-kits/kits-personalizados/ / 301
/no-solo-kits-para-bodas / 301
/no-solo-kits-para-bodas/ / 301
/nuestros-kits /#kits 301
/nuestros-kits/ /#kits 301
/category/kits-para-empresas /#kits 301
/category/kits-para-empresas/ /#kits 301
/category/eventos-de-empresa /#kits 301
/category/eventos-de-empresa/ /#kits 301
/quien-organiza-esta-fiesta /quienes-somos 301
/quien-organiza-esta-fiesta/ /quienes-somos 301
/contacto /#contacto 301
/contacto/ /#contacto 301
/politica-envios-devoluciones /#preguntas 301
/politica-envios-devoluciones/ /#preguntas 301
/condiciones-generales-privacidad /privacidad 301
/condiciones-generales-privacidad/ /privacidad 301
```

No añadas una regla que mande todo lo demás a la portada. Las páginas antiguas sin equivalente, como las de bodas o niños, deben mostrar la página de error.

### 1.5 Fotos y tipografías

- **Portada:** la primera foto se carga con prioridad (`fetchpriority="high"`) y las otras cuatro, cuando hagan falta (`loading="lazy"`). Comprueba que no se ve un hueco al pasar de foto.
- **Todas las imágenes:** añade `width` y `height`, y conviértelas a WebP sin pérdida visible.
- **Logo de Burger King:** pesa 109 KB y se muestra a 36 px de alto. Redúcelo.
- **Texto alternativo de la foto de Burger King de la portada:** «Kit de Burger King: camiseta, libreta, calcetines, bolígrafo y mini hamburguesas de chuche». Ahora dice «donuts».
- **Tipografías:** guarda DM Mono, Gloock y Hanken Grotesk en la propia web y elimina la conexión a Google Fonts. Después, borra de la política de privacidad el párrafo que habla de Google Fonts.

### 1.6 Detalles

- **Pie de página, en todas las páginas:** © 2027 Oh My Kit!
- **Nota bajo el formulario** («Al enviar este formulario…»): oscurece el texto. Tiene un contraste de 3,8 y debe llegar al menos a 4,5.

## 2. Página «Quiénes somos»

**`description` y `og:description`:**
> Oh My Kit diseña y monta a mano kits y regalos de empresa personalizados. Nació en 2013 y la dirige su fundadora, Beatriz Sánchez Paniagua.

**Nuestra historia.** Sustituye el primer párrafo, que contiene un dato incorrecto, por este:
> Oh My Kit nació en 2013 haciendo a mano kits personalizados para celebraciones. Después llegaron los encargos de empresas, y hoy trabajamos solo para ellas y para eventos. Por el camino hemos preparado kits para compañías como Burger King, CBRE, Zoetis, Microsoft, Telefónica o Netcentric.

El segundo párrafo («Trabajamos con startups…») no cambia.

**Datos estructurados de la portada:** añade `"foundingDate": "2013"` al bloque `Organization`.

## 3. Dos páginas de casos

Son dos trabajos reales que Oh My Kit ya contó en su blog antiguo. Este apartado es independiente: si se elimina, el resto del documento sigue siendo válido.

### 3.1 Formato de las dos páginas

- Misma cabecera, pie y estilo que «Quiénes somos».
- Orden: `<h1>`, entradilla, ficha con cuatro datos, foto principal, apartados con `<h2>`, resto de fotos y llamada final.
- Cada página lleva su propio `<title>`, `description`, `canonical`, `og:url`, `og:title`, `og:description` y `og:image` (la foto principal).
- Las fotos están en la web antigua, que puede bloquear las descargas automáticas. Si no puedes descargarlas, pídelas. No las sustituyas por otras.

**Llamada final, igual en las dos:**
> ¿Preparas un evento? Cuéntanos la fecha, la ocasión y cuántas personas van a recibir el kit.

Botón: Pedir propuesta → `/#contacto`. Debajo, un enlace al otro caso.

### 3.2 Netcentric

- **Archivo:** `casos/netcentric.html`
- **Dirección:** `/casos/netcentric`
- **`<title>`:** 600 kits para el evento global de Netcentric | Oh My Kit
- **`description`:** Diseñamos y montamos a mano 600 kits para el evento global de Netcentric en 2019. Así surgió la idea y esto es lo que llevaba cada uno.
- **`<h1>`:** 600 kits para el evento global de Netcentric

**Entradilla:**
> Un evento dedicado a la inspiración pedía un kit que se saltara lo previsible. Preparamos 600.

**Ficha:**

| Cliente | Ocasión | Cantidad | Año |
|---|---|---|---|
| Netcentric | Evento global de empresa | 600 kits | 2019 |

**`<h2>` El encargo**
> Netcentric ya había contado con nosotros y volvió a llamarnos para su evento global, Summit 19. Ese año giraba en torno a la inspiración, la creatividad y el trabajo en equipo, y necesitaban un kit llamativo que fuera con la idea.

**`<h2>` La idea**
> Si el evento iba de creatividad, el envase tenía que sorprender antes de abrirlo. Elegimos una bolsa plateada, un poco psicodélica, con el logo del evento. Dentro metimos cosas para probar, para jugar y para aguantar el ritmo.

**`<h2>` Qué llevaba cada kit**
- Bolsa plateada con el logo del evento
- Barrita energética y bolsita de snacks
- Peta Zetas, chicles y un bote de nubes de colores
- Pintura fluorescente para cara y cuerpo, con su toallita
- Kit de supervivencia personalizado, con chocolatina, tapones para los oídos, antifaz y espray bucal

**Fotos:**

| Orden | Foto | Texto alternativo |
|---|---|---|
| 1 (principal) | `https://ohmykit.com/wp-content/uploads/netcentric-kits-muchos-989x1024.jpg` | Bolsas plateadas con el logo del Summit 19 de Netcentric, ya montadas |
| 2 | `https://ohmykit.com/wp-content/uploads/netcentric-kit-completo-1-1024x619.jpg` | Contenido del kit de Netcentric: snacks, barrita, Peta Zetas, bote de nubes, antifaz, tapones, espray bucal y pintura fluorescente |
| 3 | `https://ohmykit.com/wp-content/uploads/boteschuches-676x1024.jpg` | Botes de nubes de colores con la etiqueta del Summit 19 |

### 3.3 Burger King

- **Archivo:** `casos/burger-king.html`
- **Dirección:** `/casos/burger-king`
- **`<title>`:** 550 welcome packs para un evento de Burger King | Oh My Kit
- **`description`:** Preparamos 550 welcome packs para un evento de Burger King España en 2019: bolsa de tela, camiseta, libreta, bolígrafo y un guiño dulce.
- **`<h1>`:** 550 welcome packs para un evento de Burger King

**Entradilla:**
> Burger King España quería dar la bienvenida a los invitados de un evento de empresa con algo original y divertido.

**Ficha:**

| Cliente | Ocasión | Cantidad | Año |
|---|---|---|---|
| Burger King España | Evento de empresa | 550 kits | 2019 |

**`<h2>` El encargo**
> Nos pidieron una bolsa de tela, una libreta, un bolígrafo y una camiseta para recibir a los invitados. Y algo más, que fuera original y divertido.

**`<h2>` La idea**
> Ese algo más fue una bolsita con dos mini hamburguesas de chuche y un mensaje: «Nunca son demasiadas hamburguesas».

**`<h2>` Qué llevaba cada kit**
- Bolsa de tela con el logo
- Camiseta de la marca
- Libreta con el logo
- Bolígrafo fabricado con materiales reciclables
- Dos mini hamburguesas de chuche con mensaje

**Fotos:**

| Orden | Foto | Texto alternativo |
|---|---|---|
| 1 (principal) | `https://ohmykit.com/wp-content/uploads/burgerking-933x1024.jpg` | Kit de Burger King: bolsa de tela, camiseta, libreta, bolígrafo y dos mini hamburguesas de chuche |
| 2 | `https://ohmykit.com/wp-content/uploads/hamburguesitas-766x1024.jpg` | Bolsitas con dos mini hamburguesas de chuche y el mensaje «Nunca son demasiadas hamburguesas» |
| 3 | `https://ohmykit.com/wp-content/uploads/kits-burger-king-768x1024.jpg` | Bolsas de tela de Burger King con la camiseta, la libreta y las chuches encima |

### 3.4 Enlaces a los casos

- **Portada, tabla de ocasiones, fila «Ferias, congresos y convenciones»:** debajo de la descripción, enlace «Ver ejemplo: 600 kits para Netcentric» → `/casos/netcentric`
- **Portada, tabla de ocasiones, fila «Welcome packs»:** debajo de la descripción, enlace «Ver ejemplo: 550 kits para Burger King» → `/casos/burger-king`
- **«Quiénes somos»:** en «Nuestra historia», enlaza los nombres Burger King y Netcentric a su caso.
- **`sitemap.xml`:** añade `https://ohmykit.com/casos/netcentric` y `https://ohmykit.com/casos/burger-king`.
- **`_redirects`:** añade estas líneas:

```
/inspire-kits /casos/netcentric 301
/inspire-kits/ /casos/netcentric 301
/nunca-son-demasiadas-hamburguesas /casos/burger-king 301
/nunca-son-demasiadas-hamburguesas/ /casos/burger-king 301
```

## 4. Comprobación final

- [ ] No queda rastro del selector de paletas, ni en la página ni en el código.
- [ ] El menú funciona a 320, 375, 700, 820 y 1.366 px, y nada se parte en dos líneas.
- [ ] Una dirección inventada muestra la página de error y responde con código 404.
- [ ] Todas las redirecciones funcionan con y sin barra final.
- [ ] La web no se conecta a Google Fonts y la política de privacidad ya no lo menciona.
- [ ] Las dos páginas de casos usan las fotos indicadas y se enlazan desde la portada y «Quiénes somos».
- [ ] No aparece ningún precio.
- [ ] Al terminar, enumera los cambios hechos y cualquier punto que no hayas podido aplicar.
