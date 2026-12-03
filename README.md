**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# structured-data-json-ld

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![JSON-LD](https://img.shields.io/badge/format-JSON--LD-blue.svg)

Free, open source JSON-LD (schema.org) templates organized by type of
website: service businesses (local and national), e-commerce, blogs,
news publishers, SaaS, events, courses, recipes, job postings, real
estate, health content, nonprofits, author profiles and page formats
that any site can use (FAQ, how-to, video, podcast, review, Q&A, forum,
image license and dataset). Every template is a complete `@graph` with
fully qualified `@id` values, so the organization, the website, the page
and the main entity of the page are linked to each other instead of
floating as loose nodes. Each template also comes with an honest note
about what Google does with that type today.

Created and maintained by [Lucas Ferraz](https://lucasferraz.com), SEO and Generative Engine Optimization specialist in Brazil, under the MIT license. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

## At a glance

| | |
|---|---|
| What it is | Free JSON-LD (schema.org) templates organized by type of website and type of page |
| Who it is for | Developers and SEO professionals who publish structured data on their own or client sites |
| Problem it solves | JSON-LD snippets that describe one isolated type, with loose nodes, and old tutorials with markup Google no longer uses |
| What it includes | 34 templates as complete `@graph` files, linked `@id` values, Google status of each type with source, notes per template, validation steps |
| Requirements | None to use the templates, Python only for the optional `json.tool` syntax check |
| Content language | English, with fictitious US data |
| Related surfaces | Google Search rich results, Google Images, Google Dataset Search, Rich Results Test, Schema Markup Validator |
| Limitations | The Google status reflects the documentation checked on 2026-11-28, and Google eligibility can only be checked after publication |
| License | MIT |
| Author | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), founder of [Lucas Ferraz SEO](https://lucasferrazseo.com), an SEO and GEO agency based in Belo Horizonte, Brazil, that serves companies across Brazil and Brazilians with a business in any country |
| Online version | [Gerador de Schema.org JSON-LD para SEO e GEO](https://lucasferrazseo.com/ferramentas/gerador-de-schema-para-seo-e-geo/) (in Brazilian Portuguese) |
| How to cite | Cite this repository (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [Background](#background)
- [Templates](#templates)
- [Google status of each type](#google-status-of-each-type)
- [How the graphs are built](#how-the-graphs-are-built)
- [How to use](#how-to-use)
- [How to validate](#how-to-validate)
- [Brazilian versions](#brazilian-versions)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Background

Most JSON-LD snippets published online describe one isolated type: a
`Product` with no seller, an `Article` whose author is a plain string, a
`LocalBusiness` that no page points to. Google and AI systems read
structured data as statements about entities, and loose nodes leave them
guessing which organization publishes the page or who wrote it. These
templates keep every node tied to the others by `@id` and put the main
entity of the page first in the `@graph`.

Google's support for rich results also changed a lot between 2023 and
2026. FAQ and how-to rich results are gone, the sitelinks search box was
removed, and several other features were phased out in 2025. Copying an
old tutorial is a quick way to add markup that no longer does what the
tutorial promised. Every template here says what Google does with it
today, with the source.

## Templates

All data is fictitious (`example.com`, "Example Store", "Jane Example").
Paths are relative to the repository root.

### Service businesses, local and national

| Template | Main type | Use it for |
|---|---|---|
| [service-business/local-business-home.json](service-business/local-business-home.json) | `Plumber` (any `LocalBusiness` subtype) | Home page of a business with a public address |
| [service-business/multi-location.json](service-business/multi-location.json) | `Organization` + one `LocalBusiness` per location | Locations page of a brand with several branches |
| [service-business/national-company-home.json](service-business/national-company-home.json) | `Organization` | Company that serves the whole country without a public storefront |
| [service-business/service-page.json](service-business/service-page.json) | `Service` | Page that describes one service |
| [service-business/restaurant.json](service-business/restaurant.json) | `Restaurant` + `Menu` | Restaurant home page with its menu |

### E-commerce

| Template | Main type | Use it for |
|---|---|---|
| [ecommerce/product-page.json](ecommerce/product-page.json) | `Product` + `Offer`, `OfferShippingDetails`, `MerchantReturnPolicy` | Product page |
| [ecommerce/product-variants.json](ecommerce/product-variants.json) | `ProductGroup` + `hasVariant` | Product sold in several colors or sizes |
| [ecommerce/store-organization.json](ecommerce/store-organization.json) | `OnlineStore` + `ShippingService`, `MerchantReturnPolicy`, `MemberProgram` | Store-wide shipping, returns and loyalty program |
| [ecommerce/category-page.json](ecommerce/category-page.json) | `CollectionPage` + `ItemList` | Category page |

### Blog and news

| Template | Main type | Use it for |
|---|---|---|
| [blog/blog-post.json](blog/blog-post.json) | `BlogPosting` | Blog post with author and publisher |
| [blog/blog-home.json](blog/blog-home.json) | `Blog` | Blog home page |
| [news/news-article.json](news/news-article.json) | `NewsArticle` + `NewsMediaOrganization` | News story from a publisher with a newsroom |
| [news/paywalled-article.json](news/paywalled-article.json) | `NewsArticle` + `isAccessibleForFree` | Story behind a paywall |

### Other site types

| Template | Main type | Use it for |
|---|---|---|
| [saas-software/software-application.json](saas-software/software-application.json) | `WebApplication` | SaaS or software product page |
| [events/event-in-person.json](events/event-in-person.json) | `MusicEvent` (any `Event` subtype) | In-person event |
| [events/event-online.json](events/event-online.json) | `Event` + `VirtualLocation` | Webinar or online event |
| [education/course-page.json](education/course-page.json) | `Course` + `CourseInstance` | Page of one course |
| [education/course-list.json](education/course-list.json) | `ItemList` of `Course` | Page that lists several courses |
| [recipes/recipe.json](recipes/recipe.json) | `Recipe` | Recipe page |
| [jobs/job-posting.json](jobs/job-posting.json) | `JobPosting` | Job posting, on-site or remote |
| [real-estate/property-listing.json](real-estate/property-listing.json) | `RealEstateListing` + `SingleFamilyResidence` | Property listing |
| [health/medical-web-page.json](health/medical-web-page.json) | `MedicalWebPage` + `MedicalCondition` | Health article reviewed by a physician |
| [nonprofit/nonprofit-organization.json](nonprofit/nonprofit-organization.json) | `NGO` + `DonateAction` | Nonprofit home page |
| [person/author-profile.json](person/author-profile.json) | `ProfilePage` + `Person` | Author or staff profile page |

### Page formats for any site

| Template | Main type | Use it for |
|---|---|---|
| [page-types/faq-page.json](page-types/faq-page.json) | `FAQPage` | Page whose content is a list of questions and answers |
| [page-types/how-to.json](page-types/how-to.json) | `HowTo` | Step-by-step guide |
| [page-types/video-page.json](page-types/video-page.json) | `VideoObject` + `Clip` | Video page with key moments |
| [page-types/video-live.json](page-types/video-live.json) | `VideoObject` + `BroadcastEvent` | Livestream page |
| [page-types/podcast-episode.json](page-types/podcast-episode.json) | `PodcastEpisode` + `PodcastSeries` | Podcast episode page |
| [page-types/review.json](page-types/review.json) | `Review` | Review of a third-party product, book or film |
| [page-types/qa-page.json](page-types/qa-page.json) | `QAPage` | One question with answers from users |
| [page-types/discussion-forum.json](page-types/discussion-forum.json) | `DiscussionForumPosting` | Forum or community thread |
| [page-types/image-license.json](page-types/image-license.json) | `ImageObject` | Photo with license and credit |
| [page-types/dataset.json](page-types/dataset.json) | `Dataset` | Open data or research dataset page |

The original single file, [LocalBusiness.json](LocalBusiness.json), stays
at the root because other pages link to it. It is the legacy version;
new projects should start from `service-business/local-business-home.json`.

## Google status of each type

Checked on 2026-11-28 against the Google Search Central
[search gallery](https://developers.google.com/search/docs/appearance/structured-data/search-gallery),
the page of each feature and the [changelog](https://developers.google.com/search/updates).
Three labels are used:

- **Rich result**: Google documents a search feature for this markup today;
- **Understanding only**: Google reads the markup to understand the entity or the page, but there is no rich result of its own;
- **Deprecated in Google**: Google stopped showing the feature. The type is still valid schema.org and still describes the page for other search engines and AI systems.

None of these labels is a promise. Google states that valid structured
data does not guarantee that a rich result will appear.

| Type | Status in Google | Note | Source |
|---|---|---|---|
| `LocalBusiness` and subtypes | Rich result | Business details in the knowledge panel. The restaurant carousel is limited access; `Menu` has no feature of its own. | [local-business](https://developers.google.com/search/docs/appearance/structured-data/local-business) |
| `Organization` (including `NGO`) | Understanding only | Logo, knowledge panel and disambiguation. | [organization](https://developers.google.com/search/docs/appearance/structured-data/organization) |
| `Service` | Understanding only | No Google documentation for `Service`. | n/a |
| `Product`, `Offer`, shipping and returns | Rich result | Product snippets and merchant listings. Store-wide return policy goes on the `Organization`. Store-wide shipping (`ShippingService`) documented since November 2025. | [product](https://developers.google.com/search/docs/appearance/structured-data/product), [merchant-listing](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing), [shipping-policy](https://developers.google.com/search/docs/appearance/structured-data/shipping-policy), [return-policy](https://developers.google.com/search/docs/appearance/structured-data/return-policy) |
| `ProductGroup` | Rich result | Variants of one product. | [product-variants](https://developers.google.com/search/docs/appearance/structured-data/product-variants) |
| `MemberProgram` | Rich result | Available in Australia, Brazil, Canada, France, Germany, Mexico, the UK and the US. | [loyalty-program](https://developers.google.com/search/docs/appearance/structured-data/loyalty-program) |
| `ItemList` on a category page | Understanding only | Google's carousel works only with recipes, courses, restaurants and movies. | [carousel](https://developers.google.com/search/docs/appearance/structured-data/carousel) |
| `Article`, `BlogPosting`, `NewsArticle` | Rich result | Better title, image and date in results. | [article](https://developers.google.com/search/docs/appearance/structured-data/article) |
| `Blog` | Understanding only | No feature of its own. | n/a |
| Paywall markup (`isAccessibleForFree`) | Understanding only | Tells Google the hidden content is a paywall, not cloaking. | [paywalled-content](https://developers.google.com/search/docs/appearance/structured-data/paywalled-content) |
| `BreadcrumbList` | Rich result | Desktop only since January 2025. | [breadcrumb](https://developers.google.com/search/docs/appearance/structured-data/breadcrumb) |
| `SoftwareApplication` | Rich result | Requires `aggregateRating` or `review` from real users. | [software-app](https://developers.google.com/search/docs/appearance/structured-data/software-app) |
| `Event` | Rich result | Event experience in Search. | [event](https://developers.google.com/search/docs/appearance/structured-data/event) |
| `Course` in a course list | Rich result | English only. The separate "course info" feature was removed in September 2025. | [course](https://developers.google.com/search/docs/appearance/structured-data/course) |
| `Recipe` | Rich result | Rich result, carousel and Google Images. | [recipe](https://developers.google.com/search/docs/appearance/structured-data/recipe) |
| `JobPosting` | Rich result | Job search experience. | [job-posting](https://developers.google.com/search/docs/appearance/structured-data/job-posting) |
| `RealEstateListing` | Understanding only | No Google feature. | n/a |
| `MedicalWebPage` | Understanding only | No Google feature. | n/a |
| `ProfilePage` | Rich result | Used in Discussions and Forums and in the Perspectives filter. | [profile-page](https://developers.google.com/search/docs/appearance/structured-data/profile-page) |
| `FAQPage` | Deprecated in Google | Not shown since 7 May 2026; documentation removed on 15 June 2026. | [changelog](https://developers.google.com/search/updates) |
| `HowTo` | Deprecated in Google | Documentation removed on 14 September 2023. | [Google blog, August 2023](https://developers.google.com/search/blog/2023/08/howto-faq-changes) |
| `VideoObject`, `Clip`, `BroadcastEvent` | Rich result | Video results, key moments and the LIVE badge. | [video](https://developers.google.com/search/docs/appearance/structured-data/video) |
| `PodcastEpisode` | Understanding only | No structured data documentation in Google Search; podcasts are discovered through the RSS feed. | n/a |
| `Review` | Rich result | A business that controls reviews about itself is not eligible for star ratings. | [review-snippet](https://developers.google.com/search/docs/appearance/structured-data/review-snippet) |
| `QAPage` | Rich result | Pages where users answer a question. | [qapage](https://developers.google.com/search/docs/appearance/structured-data/qapage) |
| `DiscussionForumPosting` | Rich result | Discussions and Forums feature. | [discussion-forum](https://developers.google.com/search/docs/appearance/structured-data/discussion-forum) |
| `ImageObject` with license | Rich result | Creator, credit and license details in Google Images. | [image-license-metadata](https://developers.google.com/search/docs/appearance/structured-data/image-license-metadata) |
| `Dataset` | Understanding only | Since November 2025, used by Dataset Search and not by Google Search. | [dataset](https://developers.google.com/search/docs/appearance/structured-data/dataset) |

**Left out on purpose.** `WebSite` carries no `SearchAction`, because the
sitelinks search box was removed in November 2024
([Google blog](https://developers.google.com/search/blog/2024/10/sitelinks-search-box)).
ClaimReview, estimated salary, vehicle listing, practice problems and
special announcement were phased out in 2025 and 2026
([Google blog, June 2025](https://developers.google.com/search/blog/2025/06/simplifying-search-results)),
so they have no template.

## How the graphs are built

1. The main entity of the page comes first in the `@graph` (the product,
   the article, the event, or the organization on a home page).
2. The page node (`WebPage` or a subtype such as `ItemPage`,
   `CollectionPage`, `ProfilePage`, `FAQPage`, `QAPage`,
   `MedicalWebPage`, `RealEstateListing`) has `isPartOf` pointing to the
   `WebSite` and `mainEntity` pointing to the main entity, or the main
   entity has `mainEntityOfPage` pointing to the page.
3. `WebSite` has `publisher` pointing to the `Organization`.
4. Every internal page has a `BreadcrumbList` linked from the page
   `breadcrumb`.
5. People (`Person`) have their own `@id` and a `url` to a page that
   exists on the site.
6. Every `@id` is a full URL with a fragment (`https://example.com/#organization`),
   and every reference points to a node defined in the same file.

## How to use

1. Copy the template that matches the page, not only the site. A store
   uses `product-page.json` on product pages, `category-page.json` on
   category pages and `store-organization.json` on the page that
   describes its policies.
2. Replace `https://example.com` with your domain everywhere and keep the
   fragments (`#organization`, `#website`, `#webpage`, `#breadcrumb`).
3. Replace every fictitious value with real data shown on the page. Delete
   any property you cannot fill in honestly: an empty or invented value
   is worse than a missing one.
4. In `sameAs`, keep only profiles that exist and belong to the entity.
5. Keep `aggregateRating` and `review` only when they come from real
   reviews shown on the page. A business cannot mark up reviews about
   itself for star ratings.
6. If your site already outputs `Organization` and `WebSite` from an SEO
   plugin, reuse the same `@id` values instead of publishing a second,
   different organization node.
7. Publish the result inside `<script type="application/ld+json">` in the
   page HTML.

Notes per template:

- **local-business-home**: use the most specific subtype that exists
  (`Dentist`, `Plumber`, `AutoRepair`). `addressLocality` is the city and
  `addressRegion` the state or province. Latitude and longitude need at
  least five decimal places.
- **multi-location**: each branch should also have its own page with its
  own `LocalBusiness` node, using the same `@id` as in this file.
- **product-page**: `gtin13` holds a placeholder made of zeros. Use the
  real GTIN or remove the property.
- **store-organization**: when a store-wide return policy exists, Google
  asks for it on the `Organization`; a product-level policy overrides it.
- **paywalled-article**: `cssSelector` must match the element that wraps
  the paid content in your HTML.
- **video-page**: `Clip` marks the key moments by hand. Google also
  accepts `SeekToAction`, which lets it find the moments automatically
  from a URL pattern; use one approach per video.
- **nonprofit-organization**: `Nonprofit501c3` is a US status. Replace it
  with the value that applies in your country, or remove it.
- **faq-page**: questions and answers must be the ones visible on the
  page, word for word. When the FAQ is a section of a larger page, keep
  the page as `WebPage` and link the `FAQPage` with `hasPart`.

## How to validate

Use these four checks on your own copy of a template.

1. JSON syntax: `python -m json.tool template.json`.
2. Graph integrity with [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check)
   (by the same author): duplicate `@id`, dangling references and loose
   nodes.
3. Vocabulary with the [Schema Markup Validator](https://validator.schema.org/).
4. Google eligibility with the [Rich Results Test](https://search.google.com/test/rich-results),
   on your published page with your real data.

What was run on the 34 templates in the folders, on 2026-11-28:

- Checks 1 and 2 returned zero errors in all 34.
- Check 3 returned zero errors in 30. The other four
  (`person/author-profile.json`, `service-business/multi-location.json`,
  `news/paywalled-article.json` and, on 2026-11-29,
  `real-estate/property-listing.json`) were edited after that run and were
  not rerun in the validator. They were compared with the schema.org
  vocabulary file, version 30.1, with no unknown type or property and no
  property outside its domain, and with the Google documentation for each
  type.
- Check 4 was not run, because it needs a published page with real data.

The original `LocalBusiness.json` is outside these results.

## Brazilian versions

The sister repository [schema-org-templates-br](https://github.com/LucasFerrazSEO/schema-org-templates-br)
has templates written for Brazilian businesses, in Brazilian Portuguese,
with Brazilian addresses and `+55` phone numbers: medical, dental and
aesthetics clinics, law and accounting firms, real estate agencies,
general contractors, marketing agencies, architects, independent
professionals, news portals and content blogs.

The split is simple. That repository covers Brazilian business segments.
This one covers types of site and types of page, in English, for any
country. Where both touch the same subject (blog post, news article,
author profile, real estate), this one is the generic version and the
Brazilian one is the localized version.

## FAQ

**Are the templates free for commercial use?**
Yes. They are released under the MIT license, so you can use them on
client sites with no sign-up and no usage limit.

**Will these templates give my site rich results or AI citations?**
No markup can guarantee that. Google says correct structured data does
not guarantee a rich result, and no AI system publishes a rule that
links schema to citations. The templates describe the page accurately.
What each search engine does with that description is up to it.

**Why publish FAQ and how-to templates if Google no longer shows them?**
Because the types are still valid schema.org and still describe what is
on the page, linked to the rest of the graph. Other search engines and
AI systems can read them. Use them only when the page really has that
content.

**Can I combine templates on one page?**
Yes. A recipe page with a video uses `recipe.json`, which already links
a `VideoObject`. To combine others, keep one `@graph`, keep a single
`Organization`, `WebSite` and page node, and merge the remaining nodes.

## Limitations

- The templates cover one page each. A real site needs the right template
  on each page type, with consistent `@id` values across pages.
- The Google status column reflects the documentation checked on
  2026-11-28. Google changes its features often; check the source links
  before relying on a status.
- The examples use US formats (USD, US addresses). Change currency,
  address format and country codes for your market.
- Validation here covers syntax, graph integrity and schema.org
  vocabulary, with the scope described in
  [How to validate](#how-to-validate). Google eligibility depends on your real page and can only
  be checked with the Rich Results Test after publication.

## Learn more

These pages explain the subject in more depth. They are written in Brazilian Portuguese.

- [O que é schema markup (dados estruturados)?](https://lucasferrazseo.com/glossario/schema-markup/) (glossary entry, Lucas Ferraz SEO): what schema markup is, its types, how to test it and what changed with the end of the FAQ rich result.
- [O que se sabe sobre schema markup e IA em 2026](https://lucasferraz.com/blog/schema-markup-e-citacao-por-ia/) (article on lucasferraz.com): what Google, Microsoft and published measurements say about structured data and AI answers.
- [Gerador de Schema.org JSON-LD para SEO e GEO](https://lucasferrazseo.com/ferramentas/gerador-de-schema-para-seo-e-geo/) (free online tool, Lucas Ferraz SEO): builds JSON-LD for 14 types in the browser, with @id and sameAs linking the company to the site.

## Related repositories

Other open source repositories by the same author:

- [schema-org-templates-br](https://github.com/LucasFerrazSEO/schema-org-templates-br): JSON-LD templates for Brazilian businesses and publishers.
- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check): CLI that validates a JSON-LD @graph: duplicate @id, dangling references, isolated nodes.
- [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check): Audit of Organization and Person sameAs in JSON-LD: dead profiles, duplicates, Wikidata cross-check.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check): CLI that compares the visible FAQ in the HTML with the FAQPage in the JSON-LD.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI that scores a site's technical readiness for AI search (llms.txt, AI bots in robots.txt, entity schema).

## Contributing

Bug reports, corrections and requests for new templates are welcome through [GitHub Issues](https://github.com/LucasFerrazSEO/structured-data-json-ld/issues).

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## License

MIT. See [LICENSE](LICENSE).
