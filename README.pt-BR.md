[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# structured-data-json-ld

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![JSON-LD](https://img.shields.io/badge/format-JSON--LD-blue.svg)

Modelos gratuitos e de código aberto de JSON-LD (schema.org) organizados
por tipo de site: empresas de serviços (locais e nacionais), e-commerce,
blog, portal de notícias, SaaS, eventos, cursos, receitas, vagas de
emprego, imóveis, conteúdo de saúde, organizações sem fins lucrativos,
perfil de autor e formatos de página que qualquer site pode usar (FAQ,
passo a passo, vídeo, podcast, resenha, pergunta e resposta, fórum,
licença de imagem e dataset). Cada modelo é um `@graph` completo com
`@id` em URL inteira, então a organização, o site, a página e a entidade
principal da página ficam ligados entre si, em vez de soltos. Cada
modelo também traz uma nota honesta sobre o que o Google faz hoje com
aquele tipo.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença MIT. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

## Resumo rápido

| | |
|---|---|
| O que é | Modelos gratuitos de JSON-LD (schema.org) organizados por tipo de site e tipo de página |
| Para quem é | Desenvolvedores e profissionais de SEO que publicam dados estruturados nos próprios sites ou em sites de clientes |
| Problema que resolve | Trechos de JSON-LD que descrevem um tipo isolado, com nós soltos, e tutoriais antigos com marcação que o Google não usa mais |
| O que inclui | 34 modelos em arquivos `@graph` completos, valores de `@id` ligados, status de cada tipo no Google com fonte, notas por modelo, passos de validação |
| Requisitos | Nenhum para usar os modelos, Python só para a conferência opcional de sintaxe com `json.tool` |
| Idioma do conteúdo | Inglês, com dados fictícios dos Estados Unidos |
| Superfícies relacionadas | Resultados avançados da Pesquisa Google, Google Imagens, Google Dataset Search, Teste de pesquisa aprimorada, Schema Markup Validator |
| Limitações | O status no Google reflete a documentação conferida em 2026-11-28, e a elegibilidade no Google só pode ser conferida depois da publicação |
| Licença | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Versão online | [Gerador de Schema.org JSON-LD para SEO e GEO](https://lucasferrazseo.com/ferramentas/gerador-de-schema-para-seo-e-geo/) |
| Como citar | Cite this repository (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [Contexto](#contexto)
- [Modelos](#modelos)
- [Status de cada tipo no Google](#status-de-cada-tipo-no-google)
- [Como os grafos são montados](#como-os-grafos-são-montados)
- [Como usar](#como-usar)
- [Como validar](#como-validar)
- [Versões brasileiras](#versões-brasileiras)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## Contexto

A maior parte dos trechos de JSON-LD publicados na internet descreve um
tipo isolado: um `Product` sem vendedor, um `Article` cujo autor é só um
texto, um `LocalBusiness` para o qual nenhuma página aponta. O Google e
os sistemas de IA leem dados estruturados como afirmações sobre
entidades, e nós soltos os deixam adivinhando qual organização publica a
página ou quem escreveu o texto. Estes modelos mantêm cada nó ligado aos
outros por `@id` e põem a entidade principal da página primeiro no
`@graph`.

O suporte do Google a resultados avançados também mudou muito entre 2023
e 2026. Os resultados de FAQ e de passo a passo acabaram, a caixa de
busca de sitelinks foi removida e vários outros recursos saíram em 2025.
Copiar um tutorial antigo é um jeito rápido de publicar marcação que não
faz mais o que o tutorial prometia. Cada modelo daqui diz o que o Google
faz com ele hoje, com a fonte.

## Modelos

Todos os dados são fictícios (`example.com`, "Example Store", "Jane
Example") e estão em inglês, porque o repositório é internacional. Os
caminhos partem da raiz do repositório.

### Empresas de serviços, locais e nacionais

| Modelo | Tipo principal | Para que serve |
|---|---|---|
| [service-business/local-business-home.json](service-business/local-business-home.json) | `Plumber` (qualquer subtipo de `LocalBusiness`) | Home de negócio com endereço público |
| [service-business/multi-location.json](service-business/multi-location.json) | `Organization` + um `LocalBusiness` por unidade | Página de unidades de uma marca com várias filiais |
| [service-business/national-company-home.json](service-business/national-company-home.json) | `Organization` | Empresa que atende o país inteiro sem loja física aberta ao público |
| [service-business/service-page.json](service-business/service-page.json) | `Service` | Página de um serviço |
| [service-business/restaurant.json](service-business/restaurant.json) | `Restaurant` + `Menu` | Home de restaurante com cardápio |

### E-commerce

| Modelo | Tipo principal | Para que serve |
|---|---|---|
| [ecommerce/product-page.json](ecommerce/product-page.json) | `Product` + `Offer`, `OfferShippingDetails`, `MerchantReturnPolicy` | Página de produto |
| [ecommerce/product-variants.json](ecommerce/product-variants.json) | `ProductGroup` + `hasVariant` | Produto vendido em várias cores ou tamanhos |
| [ecommerce/store-organization.json](ecommerce/store-organization.json) | `OnlineStore` + `ShippingService`, `MerchantReturnPolicy`, `MemberProgram` | Frete, devolução e programa de fidelidade da loja inteira |
| [ecommerce/category-page.json](ecommerce/category-page.json) | `CollectionPage` + `ItemList` | Página de categoria |

### Blog e notícias

| Modelo | Tipo principal | Para que serve |
|---|---|---|
| [blog/blog-post.json](blog/blog-post.json) | `BlogPosting` | Post com autor e publicador |
| [blog/blog-home.json](blog/blog-home.json) | `Blog` | Página inicial do blog |
| [news/news-article.json](news/news-article.json) | `NewsArticle` + `NewsMediaOrganization` | Matéria de veículo com redação |
| [news/paywalled-article.json](news/paywalled-article.json) | `NewsArticle` + `isAccessibleForFree` | Matéria com paywall |

### Outros tipos de site

| Modelo | Tipo principal | Para que serve |
|---|---|---|
| [saas-software/software-application.json](saas-software/software-application.json) | `WebApplication` | Página de SaaS ou software |
| [events/event-in-person.json](events/event-in-person.json) | `MusicEvent` (qualquer subtipo de `Event`) | Evento presencial |
| [events/event-online.json](events/event-online.json) | `Event` + `VirtualLocation` | Webinar ou evento online |
| [education/course-page.json](education/course-page.json) | `Course` + `CourseInstance` | Página de um curso |
| [education/course-list.json](education/course-list.json) | `ItemList` de `Course` | Página que lista vários cursos |
| [recipes/recipe.json](recipes/recipe.json) | `Recipe` | Página de receita |
| [jobs/job-posting.json](jobs/job-posting.json) | `JobPosting` | Vaga presencial ou remota |
| [real-estate/property-listing.json](real-estate/property-listing.json) | `RealEstateListing` + `SingleFamilyResidence` | Anúncio de imóvel |
| [health/medical-web-page.json](health/medical-web-page.json) | `MedicalWebPage` + `MedicalCondition` | Artigo de saúde revisado por médico |
| [nonprofit/nonprofit-organization.json](nonprofit/nonprofit-organization.json) | `NGO` + `DonateAction` | Home de organização sem fins lucrativos |
| [person/author-profile.json](person/author-profile.json) | `ProfilePage` + `Person` | Página de autor ou de alguém da equipe |

### Formatos de página para qualquer site

| Modelo | Tipo principal | Para que serve |
|---|---|---|
| [page-types/faq-page.json](page-types/faq-page.json) | `FAQPage` | Página cujo conteúdo é uma lista de perguntas e respostas |
| [page-types/how-to.json](page-types/how-to.json) | `HowTo` | Guia passo a passo |
| [page-types/video-page.json](page-types/video-page.json) | `VideoObject` + `Clip` | Página de vídeo com momentos-chave |
| [page-types/video-live.json](page-types/video-live.json) | `VideoObject` + `BroadcastEvent` | Página de transmissão ao vivo |
| [page-types/podcast-episode.json](page-types/podcast-episode.json) | `PodcastEpisode` + `PodcastSeries` | Página de episódio de podcast |
| [page-types/review.json](page-types/review.json) | `Review` | Resenha de produto, livro ou filme de terceiros |
| [page-types/qa-page.json](page-types/qa-page.json) | `QAPage` | Uma pergunta com respostas de usuários |
| [page-types/discussion-forum.json](page-types/discussion-forum.json) | `DiscussionForumPosting` | Tópico de fórum ou comunidade |
| [page-types/image-license.json](page-types/image-license.json) | `ImageObject` | Foto com licença e crédito |
| [page-types/dataset.json](page-types/dataset.json) | `Dataset` | Página de dados abertos ou de pesquisa |

O arquivo original, [LocalBusiness.json](LocalBusiness.json), continua na
raiz porque outras páginas apontam para ele. É a versão antiga; projeto
novo deve partir de `service-business/local-business-home.json`.

## Status de cada tipo no Google

Conferido em 28/11/2026 na
[galeria de resultados avançados](https://developers.google.com/search/docs/appearance/structured-data/search-gallery)
do Google Search Central, na página de cada recurso e no
[registro de mudanças](https://developers.google.com/search/updates).
São três rótulos:

- **Resultado avançado:** o Google documenta hoje um recurso de busca para esta marcação;
- **Só entendimento:** o Google lê a marcação para entender a entidade ou a página, mas não há resultado avançado próprio;
- **Descontinuado no Google:** o Google parou de mostrar o recurso. O tipo continua válido no schema.org e continua descrevendo a página para outros buscadores e sistemas de IA.

Nenhum desses rótulos é promessa. O Google afirma que dado estruturado
válido não garante que o resultado avançado apareça.

| Tipo | Status no Google | Observação | Fonte |
|---|---|---|---|
| `LocalBusiness` e subtipos | Resultado avançado | Dados do negócio no painel de conhecimento. O carrossel de restaurantes tem acesso limitado; `Menu` não tem recurso próprio. | [local-business](https://developers.google.com/search/docs/appearance/structured-data/local-business) |
| `Organization` (inclusive `NGO`) | Só entendimento | Logo, painel de conhecimento e desambiguação. | [organization](https://developers.google.com/search/docs/appearance/structured-data/organization) |
| `Service` | Só entendimento | O Google não tem documentação para `Service`. | n/a |
| `Product`, `Offer`, frete e devolução | Resultado avançado | Snippets de produto e listagens de comerciante. A política de devolução da loja inteira vai no `Organization`. O frete da loja inteira (`ShippingService`) é documentado desde novembro de 2025. | [product](https://developers.google.com/search/docs/appearance/structured-data/product), [merchant-listing](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing), [shipping-policy](https://developers.google.com/search/docs/appearance/structured-data/shipping-policy), [return-policy](https://developers.google.com/search/docs/appearance/structured-data/return-policy) |
| `ProductGroup` | Resultado avançado | Variantes de um produto. | [product-variants](https://developers.google.com/search/docs/appearance/structured-data/product-variants) |
| `MemberProgram` | Resultado avançado | Disponível na Austrália, Brasil, Canadá, França, Alemanha, México, Reino Unido e Estados Unidos. | [loyalty-program](https://developers.google.com/search/docs/appearance/structured-data/loyalty-program) |
| `ItemList` em página de categoria | Só entendimento | O carrossel do Google só funciona com receitas, cursos, restaurantes e filmes. | [carousel](https://developers.google.com/search/docs/appearance/structured-data/carousel) |
| `Article`, `BlogPosting`, `NewsArticle` | Resultado avançado | Título, imagem e data melhores no resultado. | [article](https://developers.google.com/search/docs/appearance/structured-data/article) |
| `Blog` | Só entendimento | Sem recurso próprio. | n/a |
| Marcação de paywall (`isAccessibleForFree`) | Só entendimento | Mostra ao Google que o conteúdo escondido é paywall, não cloaking. | [paywalled-content](https://developers.google.com/search/docs/appearance/structured-data/paywalled-content) |
| `BreadcrumbList` | Resultado avançado | Só no desktop desde janeiro de 2025. | [breadcrumb](https://developers.google.com/search/docs/appearance/structured-data/breadcrumb) |
| `SoftwareApplication` | Resultado avançado | Exige `aggregateRating` ou `review` de usuários reais. | [software-app](https://developers.google.com/search/docs/appearance/structured-data/software-app) |
| `Event` | Resultado avançado | Experiência de eventos na busca. | [event](https://developers.google.com/search/docs/appearance/structured-data/event) |
| `Course` em lista de cursos | Resultado avançado | Só em inglês. O recurso separado "course info" saiu em setembro de 2025. | [course](https://developers.google.com/search/docs/appearance/structured-data/course) |
| `Recipe` | Resultado avançado | Resultado avançado, carrossel e Google Imagens. | [recipe](https://developers.google.com/search/docs/appearance/structured-data/recipe) |
| `JobPosting` | Resultado avançado | Experiência de busca de vagas. | [job-posting](https://developers.google.com/search/docs/appearance/structured-data/job-posting) |
| `RealEstateListing` | Só entendimento | Sem recurso no Google. | n/a |
| `MedicalWebPage` | Só entendimento | Sem recurso no Google. | n/a |
| `ProfilePage` | Resultado avançado | Usado em Discussões e fóruns e no filtro Perspectivas. | [profile-page](https://developers.google.com/search/docs/appearance/structured-data/profile-page) |
| `FAQPage` | Descontinuado no Google | Não aparece desde 7 de maio de 2026; documentação removida em 15 de junho de 2026. | [registro de mudanças](https://developers.google.com/search/updates) |
| `HowTo` | Descontinuado no Google | Documentação removida em 14 de setembro de 2023. | [blog do Google, agosto de 2023](https://developers.google.com/search/blog/2023/08/howto-faq-changes) |
| `VideoObject`, `Clip`, `BroadcastEvent` | Resultado avançado | Resultados de vídeo, momentos-chave e selo AO VIVO. | [video](https://developers.google.com/search/docs/appearance/structured-data/video) |
| `PodcastEpisode` | Só entendimento | Sem documentação de dados estruturados na busca do Google; o podcast é encontrado pelo feed RSS. | n/a |
| `Review` | Resultado avançado | Empresa que controla as avaliações sobre si mesma não é elegível às estrelas. | [review-snippet](https://developers.google.com/search/docs/appearance/structured-data/review-snippet) |
| `QAPage` | Resultado avançado | Páginas em que usuários respondem a uma pergunta. | [qapage](https://developers.google.com/search/docs/appearance/structured-data/qapage) |
| `DiscussionForumPosting` | Resultado avançado | Recurso Discussões e fóruns. | [discussion-forum](https://developers.google.com/search/docs/appearance/structured-data/discussion-forum) |
| `ImageObject` com licença | Resultado avançado | Criador, crédito e licença no Google Imagens. | [image-license-metadata](https://developers.google.com/search/docs/appearance/structured-data/image-license-metadata) |
| `Dataset` | Só entendimento | Desde novembro de 2025 é usado pelo Dataset Search, e não pela busca do Google. | [dataset](https://developers.google.com/search/docs/appearance/structured-data/dataset) |

**Ficou de fora de propósito.** O `WebSite` não leva `SearchAction`,
porque a caixa de busca de sitelinks saiu em novembro de 2024
([blog do Google](https://developers.google.com/search/blog/2024/10/sitelinks-search-box)).
ClaimReview, salário estimado, anúncio de veículo, exercícios práticos e
anúncio especial saíram em 2025 e 2026
([blog do Google, junho de 2025](https://developers.google.com/search/blog/2025/06/simplifying-search-results)),
então não ganharam modelo.

## Como os grafos são montados

1. A entidade principal da página vem primeiro no `@graph` (o produto, o
   artigo, o evento ou a organização, na home).
2. O nó da página (`WebPage` ou um subtipo como `ItemPage`,
   `CollectionPage`, `ProfilePage`, `FAQPage`, `QAPage`,
   `MedicalWebPage`, `RealEstateListing`) tem `isPartOf` apontando para o
   `WebSite` e `mainEntity` apontando para a entidade principal, ou a
   entidade principal tem `mainEntityOfPage` apontando para a página.
3. O `WebSite` tem `publisher` apontando para o `Organization`.
4. Toda página interna tem um `BreadcrumbList` ligado pelo `breadcrumb`
   da página.
5. Pessoas (`Person`) têm `@id` próprio e `url` de uma página que existe
   no site.
6. Todo `@id` é uma URL inteira com fragmento (`https://example.com/#organization`),
   e toda referência aponta para um nó definido no mesmo arquivo.

## Como usar

1. Copie o modelo que corresponde à página, não só ao site. Uma loja usa
   `product-page.json` nas páginas de produto, `category-page.json` nas
   categorias e `store-organization.json` na página que descreve as
   políticas.
2. Troque `https://example.com` pelo seu domínio em todo lugar e mantenha
   os fragmentos (`#organization`, `#website`, `#webpage`, `#breadcrumb`).
3. Troque cada valor fictício pelo dado real que aparece na página.
   Apague a propriedade que você não consegue preencher com verdade:
   valor vazio ou inventado é pior do que a ausência.
4. Em `sameAs`, deixe só perfis que existem e pertencem à entidade.
5. Mantenha `aggregateRating` e `review` só quando vierem de avaliações
   reais mostradas na página. Empresa não pode marcar avaliações sobre si
   mesma para ganhar estrelas.
6. Se um plugin de SEO já gera `Organization` e `WebSite`, reaproveite os
   mesmos `@id` em vez de publicar um segundo nó de organização diferente.
7. Publique o resultado dentro de `<script type="application/ld+json">`
   no HTML da página.

Observações por modelo:

- **local-business-home:** use o subtipo mais específico que existir
  (`Dentist`, `Plumber`, `AutoRepair`). `addressLocality` é a cidade e
  `addressRegion` o estado. Latitude e longitude precisam de pelo menos
  cinco casas decimais;
- **multi-location:** cada unidade deve ter também a própria página, com
  o próprio nó `LocalBusiness`, usando o mesmo `@id` deste arquivo;
- **product-page:** `gtin13` traz um valor de exemplo só com zeros. Use o
  GTIN real ou remova a propriedade;
- **store-organization:** quando existe uma política de devolução para a
  loja inteira, o Google pede que ela fique no `Organization`; a política
  no produto prevalece sobre ela;
- **paywalled-article:** o `cssSelector` precisa corresponder ao elemento
  que envolve o conteúdo pago no seu HTML;
- **video-page:** `Clip` marca os momentos-chave à mão. O Google também
  aceita `SeekToAction`, que deixa ele achar os momentos sozinho a partir
  de um padrão de URL; use uma abordagem por vídeo;
- **nonprofit-organization:** `Nonprofit501c3` é um status dos Estados
  Unidos. Troque pelo valor que vale no seu país ou remova;
- **faq-page:** perguntas e respostas precisam ser as visíveis na página,
  palavra por palavra. Quando o FAQ é uma seção de uma página maior,
  mantenha a página como `WebPage` e ligue o `FAQPage` com `hasPart`.

## Como validar

Use estas quatro checagens na sua cópia do modelo.

1. Sintaxe do JSON: `python -m json.tool modelo.json`.
2. Integridade do grafo com o [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check)
   (do mesmo autor): `@id` duplicado, referência solta e nó isolado.
3. Vocabulário no [Schema Markup Validator](https://validator.schema.org/).
4. Elegibilidade no Google pelo [Teste de pesquisa aprimorada](https://search.google.com/test/rich-results),
   na sua página publicada, com seus dados reais.

O que rodou nos 34 modelos das pastas, em 28/11/2026:

- As checagens 1 e 2 deram zero erro nos 34;
- A checagem 3 deu zero erro em 30. Os outros quatro
  (`person/author-profile.json`, `service-business/multi-location.json`,
  `news/paywalled-article.json` e, em 29/11/2026,
  `real-estate/property-listing.json`) foram editados depois dessa rodada e não
  voltaram ao validador. Eles foram comparados com o arquivo de
  vocabulário do schema.org, versão 30.1, sem tipo ou propriedade
  inexistente e sem propriedade fora do domínio, e com a documentação do
  Google de cada tipo;
- A checagem 4 não rodou, porque exige página publicada com dados reais.

O `LocalBusiness.json` original está fora desses resultados.

## Versões brasileiras

O repositório irmão [schema-org-templates-br](https://github.com/LucasFerrazSEO/schema-org-templates-br)
tem modelos escritos para negócios brasileiros, em português, com
endereço do Brasil e telefone com `+55`: clínicas médicas,
odontológicas e de estética, advocacia, contabilidade, imobiliária,
construtora, agência de marketing, arquiteto, profissional liberal,
portal de notícias e blog de conteúdo.

A divisão é simples. Aquele repositório cobre segmentos de negócio
brasileiros. Este cobre tipos de site e tipos de página, em inglês, para
qualquer país. Onde os dois tratam do mesmo assunto (post de blog,
matéria de notícia, perfil de autor, imóveis), este é a versão genérica
e o brasileiro é a versão localizada.

## Perguntas frequentes

**Os modelos são gratuitos para uso comercial?**
Sim. Estão sob a licença MIT, então você pode usar em sites de clientes,
sem cadastro e sem limite de uso.

**Estes modelos vão dar resultado avançado ou citação em IA para o meu site?**
Nenhuma marcação garante isso. O Google diz que dado estruturado correto
não garante resultado avançado, e nenhum sistema de IA publica regra que
ligue schema a citação. Os modelos descrevem a página com precisão. O
que cada buscador faz com essa descrição é decisão dele.

**Por que publicar modelos de FAQ e de passo a passo se o Google não os mostra mais?**
Porque os tipos continuam válidos no schema.org e continuam descrevendo
o que está na página, ligados ao resto do grafo. Outros buscadores e
sistemas de IA podem lê-los. Use só quando a página tiver de fato esse
conteúdo.

**Posso combinar modelos na mesma página?**
Sim. Uma receita com vídeo usa `recipe.json`, que já liga um
`VideoObject`. Para combinar outros, mantenha um só `@graph`, um só
`Organization`, `WebSite` e nó de página, e junte os demais nós.

## Limitações

- Cada modelo cobre uma página. Um site real precisa do modelo certo em
  cada tipo de página, com `@id` coerentes entre as páginas.
- A coluna de status no Google reflete a documentação conferida em
  28/11/2026. O Google muda os recursos com frequência; confira as fontes
  antes de depender de um status.
- Os exemplos usam formatos dos Estados Unidos (USD, endereço americano).
  Ajuste moeda, formato de endereço e códigos de país para o seu mercado,
  ou use o repositório brasileiro.
- A validação daqui cobre sintaxe, integridade do grafo e vocabulário do
  schema.org, com o alcance descrito em [Como validar](#como-validar). A elegibilidade no Google depende da página real e só pode
  ser conferida no Teste de pesquisa aprimorada depois de publicada.

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [O que é schema markup (dados estruturados)?](https://lucasferrazseo.com/glossario/schema-markup/) (verbete do glossário da Lucas Ferraz SEO): o que é schema markup, os tipos, como testar e o que mudou com o fim do resultado rico de FAQ.
- [O que se sabe sobre schema markup e IA em 2026](https://lucasferraz.com/blog/schema-markup-e-citacao-por-ia/) (artigo no lucasferraz.com): o que o Google, a Microsoft e as medições publicadas dizem sobre dados estruturados e respostas de IA.
- [Gerador de Schema.org JSON-LD para SEO e GEO](https://lucasferrazseo.com/ferramentas/gerador-de-schema-para-seo-e-geo/) (ferramenta on-line gratuita da Lucas Ferraz SEO): monta JSON-LD de 14 tipos no navegador, com @id e sameAs ligando a empresa ao site.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [schema-org-templates-br](https://github.com/LucasFerrazSEO/schema-org-templates-br): Modelos de JSON-LD para negócios e publishers brasileiros.
- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check): CLI que valida um @graph JSON-LD: @id duplicado, referência solta, nó isolado.
- [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check): Auditoria do sameAs de Organization e Person no JSON-LD: perfis mortos, duplicados, conferência no Wikidata.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check): CLI que compara o FAQ visível no HTML com o FAQPage do JSON-LD.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI que pontua a prontidão técnica de um site para a busca com IA (llms.txt, bots de IA no robots.txt, schema de entidade).

## Como contribuir

Relatos de erro, correções e pedidos de novos modelos são bem-vindos pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/structured-data-json-ld/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
