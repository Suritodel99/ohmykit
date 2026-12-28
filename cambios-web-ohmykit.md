# Cambios en la web de Oh My Kit

Instrucciones para la IA que genera la web. Aplica estos cambios sobre la versión actual.

## 0. Reglas generales

- Cambia solo lo que se indica aquí. Lo que no se menciona se queda igual: diseño, colores, tipografías, animaciones, fotos, logos y lema.
- Usa los textos propuestos **literalmente**. No los resumas, amplíes ni reescribas.
- Añade **una sola sección nueva**: preguntas frecuentes. No crees secciones de casos, precios o datos prácticos, ni páginas nuevas.
- **No publiques precios, rangos de precios ni un importe mínimo.** Tampoco escribas «sin presupuesto mínimo» o «cualquier presupuesto», porque no es cierto.
- Lo que no existe es un **número mínimo de unidades**. Usa siempre «sin mínimo de unidades», no «sin pedido mínimo», que podría entenderse como importe.
- No inventes datos: ni plazos, ni cifras, ni año de fundación, ni ciudad, ni testimonios.
- Todo el texto debe estar en el HTML inicial, no cargarse después con JavaScript.
- Mantén un solo `<h1>` por página, y los títulos de sección como `<h2>`.
- La web debe seguir viéndose bien en móvil.

## 1. Título y descripción (`<head>` de la portada)

**`<title>`, `og:title` y `twitter:title`:**
> Kits y regalos de empresa personalizados | Oh My Kit

**`description`, `og:description` y `twitter:description`:**
> Kits y regalos de empresa personalizados y montados a mano para aniversarios, eventos, ferias y welcome packs. Sin mínimo de unidades. Envíos a toda España.

## 2. Portada

### 2.1 Cabecera

El lema «El kit que hace decir «Oh, My».» no cambia. Sustituye el texto que va debajo por:

> Diseñamos y montamos a mano kits y regalos de empresa personalizados para eventos, aniversarios, campañas y equipos. Sin mínimo de unidades y con envío a toda España.

### 2.2 Ocasiones (sección `#kits`)

El título no cambia. Sustituye la entradilla por:

> Cada kit nace de un momento concreto de tu empresa. Estos son los más habituales, pero si el tuyo no está en la lista, cuéntanoslo.

La tabla pasa de 4 a 6 filas, en este orden y con el mismo diseño:

| Ocasión | Qué es | Suele llevar |
|---|---|---|
| **Lanzamientos y presentaciones** | Para prensa, clientes o tu propio equipo. El kit presenta la esencia de tu producto antes de que nadie lo haya probado. | Caja rígida · Muestra de producto · Carta de presentación |
| **Ferias, congresos y convenciones** | El regalo que la gente se lleva de tu stand o de tu evento, y lo que hace que se acuerden de ti al volver a la oficina. | Bolsa de tela · Algo rico para picar · Tarjeta con QR |
| **Campañas de marketing** | Envíos físicos a clientes o futuros clientes que acompañan una campaña. Llegan a la mesa, no a la bandeja de spam. | Caja de envío · Producto protagonista · Mensaje de campaña |
| **Aniversarios de empresa** | Un regalo para celebrar los 10, 25 o 50 años con quienes los han hecho posibles. Cuenta la historia de la empresa y no acaba en un cajón. | Caja conmemorativa · Pieza de recuerdo · Algo para brindar · Mensaje para el equipo |
| **Navidad y regalos para empleados** | Para dar las gracias al equipo a final de año, o en cualquier momento que lo merezca, con algo pensado para ellos. | Caja · Algo rico · Detalle personalizado · Tarjeta de agradecimiento |
| **Welcome packs** | Kits de bienvenida para una nueva incorporación, un cliente nuevo o un partner con el que empiezas a trabajar. | Caja · Taza · Libreta · Nota de bienvenida |

### 2.3 Selección de piezas (sección `.build`)

El título no cambia. Sustituye «Cada pieza se elige para una ocasión concreta.» por:

> No trabajamos con un catálogo cerrado. Elegimos cada pieza según la ocasión, las personas que van a recibir el kit y el presupuesto, y la personalizamos con la imagen de tu marca.

### 2.4 Proceso (sección `#proceso`)

El título y la entradilla no cambian. Textos de los cuatro pasos:

1. **Nos cuentas el plan**
   > Qué evento o campaña es, en qué fecha, cuántas personas van a recibir el kit, qué presupuesto tienes en mente y qué quieres que sientan al abrirlo.
2. **Te proponemos el kit** (sin cambios)
   > Preparamos una propuesta con el contenido, el packaging y el presupuesto, y la ajustamos contigo hasta que encaje.
3. **Lo montamos a mano**
   > Cada caja se llena, se cierra y se revisa a mano, una a una. Da igual que sean diez o mil.
4. **Llega a tiempo**
   > Lo enviamos a cualquier punto de España: a tu oficina, al lugar del evento o a casa de cada empleado, para que esté listo el día que lo necesitas.

### 2.5 Preguntas frecuentes (sección nueva)

- **Posición:** después de `#proceso` y antes de `#contacto`.
- **Identificador:** `id="preguntas"`.
- **Menú:** añade «Preguntas frecuentes», con enlace a `#preguntas`, después de «Cómo trabajamos». En «Quiénes somos», el enlace debe llevar a `/#preguntas`.
- **Formato:** preguntas desplegables con `<details>` y `<summary>`, con cada pregunta como `<h3>` dentro de `<summary>`. Aplica el estilo visual del resto de la web.

**Título (`<h2>`):** Lo que nos suelen preguntar

**¿Hay un número mínimo de kits?**
> No. Preparamos desde unos pocos kits muy especiales hasta grandes tiradas para toda una plantilla o un evento.

**¿Cuánto cuesta un kit personalizado para empresas?**
> Depende de lo que lleve dentro, de la cantidad, de la personalización y de la entrega. Como cada kit se diseña desde cero, no tenemos tarifas cerradas: preparamos una propuesta a partir de tu idea y tu presupuesto.

**¿Y si no sé si mi presupuesto encaja?**
> Escríbenos igualmente. Cuéntanos qué tienes en mente y te diremos con sinceridad qué podemos hacer. Si no lo vemos viable, también te lo diremos.

**¿Hacéis envíos a toda España?**
> Sí. Enviamos los kits a cualquier punto de España, ya sea a tu oficina, al hotel o recinto del evento o a otra dirección que nos indiques.

**¿Podéis enviar los kits a varias oficinas o a casa de cada empleado?**
> Sí, las dos cosas. El número de direcciones influye en el precio, así que indícanoslo al escribirnos y lo tendremos en cuenta en la propuesta.

**¿Qué se puede personalizar?**
> El contenido, la caja o la bolsa, los colores, los mensajes y las piezas con el logo de tu empresa. También podemos incluir el nombre de cada persona cuando encaja con el diseño del kit.

**¿Con cuánta antelación hay que pedirlos?**
> Depende de la cantidad y de las piezas que haya que personalizar. Cuanto antes nos escribas, más opciones tendrás. Si tienes una fecha cerrada, dínosla y te confirmaremos si llegamos antes de empezar.

**¿Qué puedo regalar a mis empleados por el aniversario de la empresa?**
> Funciona muy bien un kit que cuente vuestra historia: una pieza de recuerdo, algo para brindar o compartir y un mensaje dirigido al equipo. Lo diseñamos a partir de los años que celebráis, los valores de la empresa y las personas que lo van a recibir.

**¿Trabajáis también con particulares?**
> No. Diseñamos kits solo para empresas y eventos.

### 2.6 Contacto (sección `#contacto`)

El título no cambia. Sustituye el texto por:

> Con la fecha, la ocasión y cuántas personas lo van a recibir ya podemos preparar una primera propuesta. ¿Aún no lo tienes todo claro? Escríbenos igualmente y le damos forma juntos.

Añade un campo al formulario, después de «Número de kits»:

- **Etiqueta:** Presupuesto aproximado (opcional)
- **Texto de ayuda:** Por kit o en total, como te resulte más fácil
- **Tipo:** texto libre, `name="presupuesto"`, **no obligatorio** y sin importe mínimo ni aviso de error

No modifiques el resto de campos, los campos ocultos ni el sistema de envío del formulario.

### 2.7 Pie de página (todas las páginas)

Añade esta línea:

> Kits y regalos de empresa personalizados, montados a mano. Envíos a toda España.

## 3. Página «Quiénes somos»

El título principal no cambia.

**Entradilla:**
> Oh My Kit diseña y monta a mano kits y regalos de empresa personalizados. Trabajamos sin catálogo cerrado y sin mínimo de unidades, y enviamos a toda España.

**Nuestra historia:**
> Beatriz Sánchez Paniagua fundó Oh My Kit con una idea sencilla: un regalo de empresa puede decir mucho más que un logo en un bolígrafo. Desde entonces hemos preparado kits para compañías como Burger King, CBRE, Zoetis, Microsoft o Telefónica.
>
> Trabajamos con startups y con grandes multinacionales. Nos llaman para lanzar un producto, acudir a una feria, celebrar un aniversario, dar la bienvenida a alguien o agradecer el trabajo del equipo.

**Nuestra misión y nuestros valores:** sin cambios.

**Nuestra visión:** elimina este bloque y ajusta el diseño para que no quede un hueco.

**Quién hay detrás:**
> Al frente está Beatriz Sánchez Paniagua, fundadora de Oh My Kit y responsable de que cada kit salga del taller como tiene que salir.

## 4. Ajustes técnicos

1. **Direcciones sin `.html`.** Usa `/quienes-somos`, `/aviso-legal` y `/privacidad` en los enlaces internos y en las etiquetas `canonical` y `og:url`. Actualiza también `/quienes-somos` en `sitemap.xml`. Los nombres de los archivos no cambian.
2. **Instagram.** Sustituye el enlace `#` por `https://www.instagram.com/ohmykit/` en todas las páginas.
3. **Política de privacidad.** Si enumera los datos que recoge el formulario, añade «presupuesto aproximado».
4. **Textos legales.** No rellenes ni inventes el NIF (Número de Identificación Fiscal) ni el domicilio, y no quites el aviso de borrador. Se completarán a mano.
5. **Redirecciones.** Crea un archivo `_redirects` junto a los archivos públicos de la web, con este contenido:

```
/kits-para-empresas/ / 301
/nuestros-kits/kits-para-empresas/ / 301
/quien-organiza-esta-fiesta/ /quienes-somos 301
```

6. **Datos estructurados.** Añade este bloque dentro del `<head>` de la portada:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Oh My Kit",
  "url": "https://ohmykit.com/",
  "logo": "https://ohmykit.com/apple-touch-icon.png",
  "email": "hola@ohmykit.com",
  "description": "Kits y regalos de empresa personalizados, diseñados a medida y montados a mano, sin mínimo de unidades y con envío a toda España.",
  "founder": {
    "@type": "Person",
    "name": "Beatriz Sánchez Paniagua"
  },
  "areaServed": {
    "@type": "Country",
    "name": "España"
  },
  "sameAs": ["https://www.instagram.com/ohmykit/"]
}
</script>
```

## 5. Comprobación final

- [ ] No aparece ningún precio ni las expresiones «sin presupuesto mínimo» o «sin pedido mínimo».
- [ ] La tabla de ocasiones tiene 6 filas y las preguntas frecuentes son 9.
- [ ] Las respuestas están en el HTML inicial aunque aparezcan plegadas.
- [ ] El formulario se envía con el campo de presupuesto vacío y también relleno.
- [ ] El menú, con el nuevo enlace, cabe bien en móvil y en escritorio.
- [ ] Todos los enlaces funcionan, incluidos los de «Quiénes somos» a la portada.
- [ ] Al terminar, enumera los cambios hechos y cualquier punto que no hayas podido aplicar.
