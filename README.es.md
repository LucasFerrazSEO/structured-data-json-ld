[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# structured-data-json-ld

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![JSON-LD](https://img.shields.io/badge/format-JSON--LD-blue.svg)

Plantillas JSON-LD (schema.org) gratuitas y de código abierto organizadas
por tipo de sitio web: empresas de servicios (locales y nacionales),
comercio electrónico, blogs, medios de noticias, SaaS, eventos, cursos,
recetas, ofertas de empleo, inmuebles, contenido de salud, organizaciones
sin fines de lucro, perfiles de autor y formatos de página que cualquier
sitio puede usar (FAQ, guía paso a paso, video, pódcast, reseña, preguntas y
respuestas, foro, licencia de imagen y conjunto de datos). Cada plantilla es
un `@graph` completo con valores de `@id` totalmente calificados, de modo
que la organización, el sitio web, la página y la entidad principal de la
página quedan enlazados entre sí en lugar de flotar como nodos sueltos.
Cada plantilla viene además con una nota honesta sobre lo que Google hace
hoy con ese tipo.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Plantillas gratuitas de JSON-LD (schema.org) organizadas por tipo de sitio y tipo de página |
| Para quién es | Desarrolladores y profesionales de SEO que publican datos estructurados en sus propios sitios o en sitios de clientes |
| Problema que resuelve | Fragmentos de JSON-LD que describen un tipo aislado, con nodos sueltos, y tutoriales antiguos con marcado que Google ya no usa |
| Qué incluye | 34 plantillas en archivos `@graph` completos, valores de `@id` enlazados, estado de cada tipo en Google con fuente, notas por plantilla, pasos de validación |
| Requisitos | Ninguno para usar las plantillas, Python solo para la revisión opcional de sintaxis con `json.tool` |
| Idioma del contenido | Inglés, con datos ficticios de Estados Unidos |
| Superficies relacionadas | Resultados enriquecidos de la Búsqueda de Google, Google Imágenes, Google Dataset Search, Prueba de resultados enriquecidos, Schema Markup Validator |
| Limitaciones | El estado en Google refleja la documentación revisada el 2026-11-28, y la elegibilidad en Google solo se puede comprobar después de la publicación |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Versión en línea | [Gerador de Schema.org JSON-LD para SEO e GEO](https://lucasferrazseo.com/ferramentas/gerador-de-schema-para-seo-e-geo/) (en portugués de Brasil) |
| Cómo citar | Cite this repository (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Plantillas](#plantillas)
- [Estado de cada tipo en Google](#estado-de-cada-tipo-en-google)
- [Cómo se construyen los grafos](#cómo-se-construyen-los-grafos)
- [Cómo usarlas](#cómo-usarlas)
- [Cómo validar](#cómo-validar)
- [Versiones brasileñas](#versiones-brasileñas)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

La mayoría de los fragmentos JSON-LD publicados en internet describen un
solo tipo aislado: un `Product` sin vendedor, un `Article` cuyo autor es un
simple texto, un `LocalBusiness` al que ninguna página apunta. Google y los
sistemas de IA leen los datos estructurados como afirmaciones sobre
entidades, y los nodos sueltos los dejan adivinando qué organización publica
la página o quién la escribió. Estas plantillas mantienen cada nodo unido a
los demás por `@id` y ponen la entidad principal de la página en primer
lugar en el `@graph`.

El soporte de Google para los resultados enriquecidos también cambió mucho
entre 2023 y 2026. Los resultados enriquecidos de FAQ y de guías paso a paso
desaparecieron, el cuadro de búsqueda de sitelinks se eliminó y varias otras
funciones se retiraron en 2025. Copiar un tutorial antiguo es una forma
rápida de añadir un marcado que ya no hace lo que el tutorial prometía.
Cada plantilla de aquí dice lo que Google hace hoy con ella, con la fuente.

## Plantillas

Todos los datos son ficticios (`example.com`, "Example Store", "Jane
Example"). Las rutas son relativas a la raíz del repositorio.

### Empresas de servicios, locales y nacionales

| Plantilla | Tipo principal | Úsala para |
|---|---|---|
| [service-business/local-business-home.json](service-business/local-business-home.json) | `Plumber` (cualquier subtipo de `LocalBusiness`) | Página de inicio de un negocio con dirección pública |
| [service-business/multi-location.json](service-business/multi-location.json) | `Organization` + un `LocalBusiness` por sede | Página de sedes de una marca con varias sucursales |
| [service-business/national-company-home.json](service-business/national-company-home.json) | `Organization` | Empresa que atiende a todo el país sin local abierto al público |
| [service-business/service-page.json](service-business/service-page.json) | `Service` | Página que describe un servicio |
| [service-business/restaurant.json](service-business/restaurant.json) | `Restaurant` + `Menu` | Página de inicio de un restaurante con su menú |

### Comercio electrónico

| Plantilla | Tipo principal | Úsala para |
|---|---|---|
| [ecommerce/product-page.json](ecommerce/product-page.json) | `Product` + `Offer`, `OfferShippingDetails`, `MerchantReturnPolicy` | Página de producto |
| [ecommerce/product-variants.json](ecommerce/product-variants.json) | `ProductGroup` + `hasVariant` | Producto vendido en varios colores o tallas |
| [ecommerce/store-organization.json](ecommerce/store-organization.json) | `OnlineStore` + `ShippingService`, `MerchantReturnPolicy`, `MemberProgram` | Envío, devoluciones y programa de fidelidad de toda la tienda |
| [ecommerce/category-page.json](ecommerce/category-page.json) | `CollectionPage` + `ItemList` | Página de categoría |

### Blog y noticias

| Plantilla | Tipo principal | Úsala para |
|---|---|---|
| [blog/blog-post.json](blog/blog-post.json) | `BlogPosting` | Entrada de blog con autor y editor |
| [blog/blog-home.json](blog/blog-home.json) | `Blog` | Página de inicio del blog |
| [news/news-article.json](news/news-article.json) | `NewsArticle` + `NewsMediaOrganization` | Noticia de un medio con redacción |
| [news/paywalled-article.json](news/paywalled-article.json) | `NewsArticle` + `isAccessibleForFree` | Noticia detrás de un muro de pago |

### Otros tipos de sitio

| Plantilla | Tipo principal | Úsala para |
|---|---|---|
| [saas-software/software-application.json](saas-software/software-application.json) | `WebApplication` | Página de producto SaaS o de software |
| [events/event-in-person.json](events/event-in-person.json) | `MusicEvent` (cualquier subtipo de `Event`) | Evento presencial |
| [events/event-online.json](events/event-online.json) | `Event` + `VirtualLocation` | Webinar o evento en línea |
| [education/course-page.json](education/course-page.json) | `Course` + `CourseInstance` | Página de un curso |
| [education/course-list.json](education/course-list.json) | `ItemList` de `Course` | Página que lista varios cursos |
| [recipes/recipe.json](recipes/recipe.json) | `Recipe` | Página de receta |
| [jobs/job-posting.json](jobs/job-posting.json) | `JobPosting` | Oferta de empleo, presencial o remota |
| [real-estate/property-listing.json](real-estate/property-listing.json) | `RealEstateListing` + `SingleFamilyResidence` | Anuncio de inmueble |
| [health/medical-web-page.json](health/medical-web-page.json) | `MedicalWebPage` + `MedicalCondition` | Artículo de salud revisado por un médico |
| [nonprofit/nonprofit-organization.json](nonprofit/nonprofit-organization.json) | `NGO` + `DonateAction` | Página de inicio de una organización sin fines de lucro |
| [person/author-profile.json](person/author-profile.json) | `ProfilePage` + `Person` | Página de perfil de autor o de miembro del equipo |

### Formatos de página para cualquier sitio

| Plantilla | Tipo principal | Úsala para |
|---|---|---|
| [page-types/faq-page.json](page-types/faq-page.json) | `FAQPage` | Página cuyo contenido es una lista de preguntas y respuestas |
| [page-types/how-to.json](page-types/how-to.json) | `HowTo` | Guía paso a paso |
| [page-types/video-page.json](page-types/video-page.json) | `VideoObject` + `Clip` | Página de video con momentos clave |
| [page-types/video-live.json](page-types/video-live.json) | `VideoObject` + `BroadcastEvent` | Página de transmisión en directo |
| [page-types/podcast-episode.json](page-types/podcast-episode.json) | `PodcastEpisode` + `PodcastSeries` | Página de episodio de pódcast |
| [page-types/review.json](page-types/review.json) | `Review` | Reseña de un producto, libro o película de terceros |
| [page-types/qa-page.json](page-types/qa-page.json) | `QAPage` | Una pregunta con respuestas de usuarios |
| [page-types/discussion-forum.json](page-types/discussion-forum.json) | `DiscussionForumPosting` | Hilo de foro o de comunidad |
| [page-types/image-license.json](page-types/image-license.json) | `ImageObject` | Foto con licencia y crédito |
| [page-types/dataset.json](page-types/dataset.json) | `Dataset` | Página de datos abiertos o de conjunto de datos de investigación |

El archivo único original, [LocalBusiness.json](LocalBusiness.json), sigue
en la raíz porque otras páginas enlazan a él. Es la versión heredada; los
proyectos nuevos deberían partir de `service-business/local-business-home.json`.

## Estado de cada tipo en Google

Comprobado el 2026-11-28 en la
[galería de búsqueda](https://developers.google.com/search/docs/appearance/structured-data/search-gallery)
de Google Search Central, en la página de cada función y en el
[registro de cambios](https://developers.google.com/search/updates).
Se usan tres etiquetas:

- **Resultado enriquecido**: Google documenta hoy una función de búsqueda para este marcado;
- **Solo comprensión**: Google lee el marcado para entender la entidad o la página, pero no hay un resultado enriquecido propio;
- **Retirado en Google**: Google dejó de mostrar la función. El tipo sigue siendo schema.org válido y sigue describiendo la página para otros buscadores y sistemas de IA.

Ninguna de estas etiquetas es una promesa. Google afirma que unos datos
estructurados válidos no garantizan que aparezca un resultado enriquecido.

| Tipo | Estado en Google | Nota | Fuente |
|---|---|---|---|
| `LocalBusiness` y subtipos | Resultado enriquecido | Datos del negocio en el panel de conocimiento. El carrusel de restaurantes es de acceso limitado; `Menu` no tiene función propia. | [local-business](https://developers.google.com/search/docs/appearance/structured-data/local-business) |
| `Organization` (incluido `NGO`) | Solo comprensión | Logotipo, panel de conocimiento y desambiguación. | [organization](https://developers.google.com/search/docs/appearance/structured-data/organization) |
| `Service` | Solo comprensión | Sin documentación de Google para `Service`. | n/a |
| `Product`, `Offer`, envío y devoluciones | Resultado enriquecido | Fragmentos de producto y fichas de comerciante. La política de devoluciones de toda la tienda va en la `Organization`. El envío de toda la tienda (`ShippingService`) está documentado desde noviembre de 2025. | [product](https://developers.google.com/search/docs/appearance/structured-data/product), [merchant-listing](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing), [shipping-policy](https://developers.google.com/search/docs/appearance/structured-data/shipping-policy), [return-policy](https://developers.google.com/search/docs/appearance/structured-data/return-policy) |
| `ProductGroup` | Resultado enriquecido | Variantes de un producto. | [product-variants](https://developers.google.com/search/docs/appearance/structured-data/product-variants) |
| `MemberProgram` | Resultado enriquecido | Disponible en Alemania, Australia, Brasil, Canadá, Estados Unidos, Francia, México y el Reino Unido. | [loyalty-program](https://developers.google.com/search/docs/appearance/structured-data/loyalty-program) |
| `ItemList` en una página de categoría | Solo comprensión | El carrusel de Google solo funciona con recetas, cursos, restaurantes y películas. | [carousel](https://developers.google.com/search/docs/appearance/structured-data/carousel) |
| `Article`, `BlogPosting`, `NewsArticle` | Resultado enriquecido | Mejor título, imagen y fecha en los resultados. | [article](https://developers.google.com/search/docs/appearance/structured-data/article) |
| `Blog` | Solo comprensión | Sin función propia. | n/a |
| Marcado de muro de pago (`isAccessibleForFree`) | Solo comprensión | Indica a Google que el contenido oculto es un muro de pago, no cloaking. | [paywalled-content](https://developers.google.com/search/docs/appearance/structured-data/paywalled-content) |
| `BreadcrumbList` | Resultado enriquecido | Solo en escritorio desde enero de 2025. | [breadcrumb](https://developers.google.com/search/docs/appearance/structured-data/breadcrumb) |
| `SoftwareApplication` | Resultado enriquecido | Requiere `aggregateRating` o `review` de usuarios reales. | [software-app](https://developers.google.com/search/docs/appearance/structured-data/software-app) |
| `Event` | Resultado enriquecido | Experiencia de eventos en la Búsqueda. | [event](https://developers.google.com/search/docs/appearance/structured-data/event) |
| `Course` en una lista de cursos | Resultado enriquecido | Solo en inglés. La función separada "course info" se eliminó en septiembre de 2025. | [course](https://developers.google.com/search/docs/appearance/structured-data/course) |
| `Recipe` | Resultado enriquecido | Resultado enriquecido, carrusel y Google Imágenes. | [recipe](https://developers.google.com/search/docs/appearance/structured-data/recipe) |
| `JobPosting` | Resultado enriquecido | Experiencia de búsqueda de empleo. | [job-posting](https://developers.google.com/search/docs/appearance/structured-data/job-posting) |
| `RealEstateListing` | Solo comprensión | Sin función de Google. | n/a |
| `MedicalWebPage` | Solo comprensión | Sin función de Google. | n/a |
| `ProfilePage` | Resultado enriquecido | Se usa en Debates y foros y en el filtro Perspectivas. | [profile-page](https://developers.google.com/search/docs/appearance/structured-data/profile-page) |
| `FAQPage` | Retirado en Google | No se muestra desde el 7 de mayo de 2026; documentación eliminada el 15 de junio de 2026. | [changelog](https://developers.google.com/search/updates) |
| `HowTo` | Retirado en Google | Documentación eliminada el 14 de septiembre de 2023. | [Blog de Google, agosto de 2023](https://developers.google.com/search/blog/2023/08/howto-faq-changes) |
| `VideoObject`, `Clip`, `BroadcastEvent` | Resultado enriquecido | Resultados de video, momentos clave y la insignia EN DIRECTO. | [video](https://developers.google.com/search/docs/appearance/structured-data/video) |
| `PodcastEpisode` | Solo comprensión | Sin documentación de datos estructurados en la Búsqueda de Google; los pódcasts se descubren por el feed RSS. | n/a |
| `Review` | Resultado enriquecido | Un negocio que controla las reseñas sobre sí mismo no es apto para las estrellas de valoración. | [review-snippet](https://developers.google.com/search/docs/appearance/structured-data/review-snippet) |
| `QAPage` | Resultado enriquecido | Páginas en las que los usuarios responden una pregunta. | [qapage](https://developers.google.com/search/docs/appearance/structured-data/qapage) |
| `DiscussionForumPosting` | Resultado enriquecido | Función Debates y foros. | [discussion-forum](https://developers.google.com/search/docs/appearance/structured-data/discussion-forum) |
| `ImageObject` con licencia | Resultado enriquecido | Datos de creador, crédito y licencia en Google Imágenes. | [image-license-metadata](https://developers.google.com/search/docs/appearance/structured-data/image-license-metadata) |
| `Dataset` | Solo comprensión | Desde noviembre de 2025, lo usa Dataset Search y no la Búsqueda de Google. | [dataset](https://developers.google.com/search/docs/appearance/structured-data/dataset) |

**Dejados fuera a propósito.** `WebSite` no lleva `SearchAction`, porque el
cuadro de búsqueda de sitelinks se eliminó en noviembre de 2024
([blog de Google](https://developers.google.com/search/blog/2024/10/sitelinks-search-box)).
ClaimReview, salario estimado, anuncio de vehículo, problemas de práctica y
anuncio especial se retiraron en 2025 y 2026
([blog de Google, junio de 2025](https://developers.google.com/search/blog/2025/06/simplifying-search-results)),
así que no tienen plantilla.

## Cómo se construyen los grafos

1. La entidad principal de la página va primero en el `@graph` (el
   producto, el artículo, el evento, o la organización en una página de
   inicio).
2. El nodo de la página (`WebPage` o un subtipo como `ItemPage`,
   `CollectionPage`, `ProfilePage`, `FAQPage`, `QAPage`,
   `MedicalWebPage`, `RealEstateListing`) tiene `isPartOf` apuntando al
   `WebSite` y `mainEntity` apuntando a la entidad principal, o la entidad
   principal tiene `mainEntityOfPage` apuntando a la página.
3. `WebSite` tiene `publisher` apuntando a la `Organization`.
4. Cada página interna tiene un `BreadcrumbList` enlazado desde el
   `breadcrumb` de la página.
5. Las personas (`Person`) tienen su propio `@id` y una `url` a una página
   que existe en el sitio.
6. Cada `@id` es una URL completa con fragmento (`https://example.com/#organization`),
   y cada referencia apunta a un nodo definido en el mismo archivo.

## Cómo usarlas

1. Copia la plantilla que corresponde a la página, no solo al sitio. Una
   tienda usa `product-page.json` en las páginas de producto,
   `category-page.json` en las páginas de categoría y
   `store-organization.json` en la página que describe sus políticas.
2. Sustituye `https://example.com` por tu dominio en todas partes y
   conserva los fragmentos (`#organization`, `#website`, `#webpage`,
   `#breadcrumb`).
3. Sustituye cada valor ficticio por datos reales que se muestren en la
   página. Elimina cualquier propiedad que no puedas completar con
   honestidad: un valor vacío o inventado es peor que uno ausente.
4. En `sameAs`, conserva solo perfiles que existan y pertenezcan a la
   entidad.
5. Conserva `aggregateRating` y `review` solo cuando provengan de reseñas
   reales mostradas en la página. Un negocio no puede marcar reseñas sobre
   sí mismo para obtener estrellas de valoración.
6. Si tu sitio ya genera `Organization` y `WebSite` desde un plugin de SEO,
   reutiliza los mismos valores de `@id` en lugar de publicar un segundo
   nodo de organización distinto.
7. Publica el resultado dentro de `<script type="application/ld+json">` en
   el HTML de la página.

Notas por plantilla:

- **local-business-home**: usa el subtipo más específico que exista
  (`Dentist`, `Plumber`, `AutoRepair`). `addressLocality` es la ciudad y
  `addressRegion` el estado o la provincia. La latitud y la longitud
  necesitan al menos cinco decimales.
- **multi-location**: cada sucursal debería tener también su propia página
  con su propio nodo `LocalBusiness`, usando el mismo `@id` que en este
  archivo.
- **product-page**: `gtin13` contiene un marcador de posición hecho de
  ceros. Usa el GTIN real o elimina la propiedad.
- **store-organization**: cuando existe una política de devoluciones para
  toda la tienda, Google la pide en la `Organization`; una política a nivel
  de producto la sustituye.
- **paywalled-article**: `cssSelector` debe coincidir con el elemento que
  envuelve el contenido de pago en tu HTML.
- **video-page**: `Clip` marca los momentos clave a mano. Google también
  acepta `SeekToAction`, que le permite encontrar los momentos
  automáticamente a partir de un patrón de URL; usa un solo enfoque por
  video.
- **nonprofit-organization**: `Nonprofit501c3` es un estatus de Estados
  Unidos. Sustitúyelo por el valor que corresponda en tu país, o elimínalo.
- **faq-page**: las preguntas y respuestas deben ser las visibles en la
  página, palabra por palabra. Cuando el FAQ es una sección de una página
  más grande, mantén la página como `WebPage` y enlaza el `FAQPage` con
  `hasPart`.

## Cómo validar

Usa estas cuatro verificaciones en tu copia de la plantilla.

1. Sintaxis JSON: `python -m json.tool template.json`.
2. Integridad del grafo con [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check)
   (del mismo autor): `@id` duplicados, referencias sueltas y nodos
   sueltos.
3. Vocabulario con el [Schema Markup Validator](https://validator.schema.org/).
4. Aptitud en Google con la [prueba de resultados enriquecidos](https://search.google.com/test/rich-results),
   en tu página publicada con tus datos reales.

Lo que se ejecutó en las 34 plantillas de las carpetas, el 2026-11-28:

- Las verificaciones 1 y 2 dieron cero errores en las 34.
- La verificación 3 dio cero errores en 30. Las otras cuatro
  (`person/author-profile.json`, `service-business/multi-location.json`,
  `news/paywalled-article.json` y, el 2026-11-29,
  `real-estate/property-listing.json`) se editaron después de esa ejecución y no
  volvieron al validador. Se compararon con el archivo de vocabulario de
  schema.org, versión 30.1, sin tipos ni propiedades inexistentes y sin
  propiedades fuera de su dominio, y con la documentación de Google de
  cada tipo.
- La verificación 4 no se ejecutó, porque exige una página publicada con
  datos reales.

El `LocalBusiness.json` original queda fuera de estos resultados.

## Versiones brasileñas

El repositorio hermano [schema-org-templates-br](https://github.com/LucasFerrazSEO/schema-org-templates-br)
tiene plantillas escritas para empresas brasileñas, en portugués de Brasil,
con direcciones brasileñas y números de teléfono `+55`: clínicas médicas,
odontológicas y de estética, despachos de abogados y de contabilidad,
inmobiliarias, constructoras, agencias de marketing, arquitectos,
profesionales independientes, portales de noticias y blogs de contenido.

La división es simple. Ese repositorio cubre segmentos de negocio
brasileños. Este cubre tipos de sitio y tipos de página, en inglés, para
cualquier país. Donde ambos tocan el mismo tema (entrada de blog, noticia,
perfil de autor, inmuebles), este es la versión genérica y el brasileño es
la versión localizada.

## Preguntas frecuentes

**¿Las plantillas son gratuitas para uso comercial?**
Sí. Se publican con licencia MIT, así que puedes usarlas en sitios de
clientes sin registro y sin límite de uso.

**¿Estas plantillas le darán a mi sitio resultados enriquecidos o citas en IA?**
Ningún marcado puede garantizarlo. Google dice que unos datos estructurados
correctos no garantizan un resultado enriquecido, y ningún sistema de IA
publica una regla que vincule el schema con las citas. Las plantillas
describen la página con precisión. Lo que cada buscador haga con esa
descripción depende de él.

**¿Por qué publicar plantillas de FAQ y de guía paso a paso si Google ya no las muestra?**
Porque los tipos siguen siendo schema.org válido y siguen describiendo lo
que hay en la página, enlazado al resto del grafo. Otros buscadores y
sistemas de IA pueden leerlos. Úsalos solo cuando la página tenga realmente
ese contenido.

**¿Puedo combinar plantillas en una página?**
Sí. Una página de receta con video usa `recipe.json`, que ya enlaza un
`VideoObject`. Para combinar otras, mantén un solo `@graph`, mantén una
única `Organization`, un único `WebSite` y un único nodo de página, y
fusiona los nodos restantes.

## Limitaciones

- Las plantillas cubren una página cada una. Un sitio real necesita la
  plantilla correcta en cada tipo de página, con valores de `@id`
  coherentes entre páginas.
- La columna de estado en Google refleja la documentación comprobada el
  2026-11-28. Google cambia sus funciones a menudo; revisa los enlaces de
  las fuentes antes de confiar en un estado.
- Los ejemplos usan formatos de Estados Unidos (USD, direcciones de EE.
  UU.). Cambia la moneda, el formato de dirección y los códigos de país
  para tu mercado.
- La validación de aquí cubre sintaxis, integridad del grafo y vocabulario
  de schema.org, con el alcance descrito en
  [Cómo validar](#cómo-validar). La aptitud en Google depende de tu página real y solo se
  puede comprobar con la prueba de resultados enriquecidos después de la
  publicación.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é schema markup (dados estruturados)?](https://lucasferrazseo.com/glossario/schema-markup/) (entrada del glosario de Lucas Ferraz SEO): qué es el schema markup, sus tipos, cómo probarlo y qué cambió con el fin del resultado enriquecido de FAQ.
- [O que se sabe sobre schema markup e IA em 2026](https://lucasferraz.com/blog/schema-markup-e-citacao-por-ia/) (artículo en lucasferraz.com): lo que Google, Microsoft y las mediciones publicadas dicen sobre los datos estructurados y las respuestas de IA.
- [Gerador de Schema.org JSON-LD para SEO e GEO](https://lucasferrazseo.com/ferramentas/gerador-de-schema-para-seo-e-geo/) (herramienta en línea gratuita de Lucas Ferraz SEO): arma JSON-LD de 14 tipos en el navegador, con @id y sameAs que enlazan la empresa con el sitio.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [schema-org-templates-br](https://github.com/LucasFerrazSEO/schema-org-templates-br): Plantillas de JSON-LD para negocios y publishers brasileños.
- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check): CLI que valida un @graph JSON-LD: @id duplicado, referencias sueltas, nodos aislados.
- [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check): Auditoría del sameAs de Organization y Person en JSON-LD: perfiles caídos, duplicados, verificación en Wikidata.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check): CLI que compara las preguntas frecuentes visibles en el HTML con el FAQPage del JSON-LD.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI que puntúa la preparación técnica de un sitio para la búsqueda con IA (llms.txt, bots de IA en robots.txt, schema de entidad).

## Cómo contribuir

Los reportes de errores, las correcciones y las solicitudes de nuevas plantillas son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/structured-data-json-ld/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Consulta [LICENSE](LICENSE).
