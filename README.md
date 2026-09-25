# Structured-Data-JSON-LD

Template gratuito e de código aberto de dados estruturados (JSON-LD)
para `LocalBusiness`/`Organization`, pronto para preencher e colar no
`<head>` do site dentro de uma tag `<script type="application/ld+json">`.

## O que é / o problema que ele resolve

Escrever JSON-LD do zero é fácil de errar: campo obrigatório faltando,
`addressLocality`/`addressRegion` trocados, tipo `@type` com a
capitalização errada. Este arquivo já vem com a estrutura completa de
um negócio local (nome, endereço, contato, horário, área de
atendimento, ofertas) — você só substitui os valores de exemplo pelos
reais.

## Como usar, passo a passo

1. Abra `LocalBusiness.json` e substitua todo valor em maiúsculas
   (`YOUR COMPANY NAME`, `YOURURL.com`, `CITY`, `STATE`...) pelo dado
   real do seu negócio.
2. Cole o conteúdo dentro de uma tag `<script>` no `<head>` do site:

   ```html
   <script type="application/ld+json">
   { ... conteúdo do LocalBusiness.json preenchido ... }
   </script>
   ```

3. Valide o JSON-LD antes de publicar. Duas opções:
   - [Rich Results Test](https://search.google.com/test/rich-results) do
     Google, direto na URL publicada.
   - [`jsonld-graph-check`](https://github.com/LucasFerrazSEO/jsonld-graph-check),
     outra ferramenta deste mesmo autor: roda localmente e sem enviar
     dado nenhum para fora da sua máquina, útil antes mesmo de
     publicar a página.

## Campos que merecem atenção

- `addressLocality` é a **cidade**; `addressRegion` é o **estado**. É comum
  trocar os dois — confira antes de publicar.
- `@id` já vem como `https://YOURURL.com/#LocalBusiness` — troque
  `YOURURL.com` pelo domínio real. Um `@id` com a URL completa (em vez
  de só `#LocalBusiness`) evita ambiguidade se esse mesmo bloco for
  reaproveitado em mais de uma página.
- `telephone` aparece em três lugares (`telephone` principal,
  `contactPoint` e `location`) — mantenha o mesmo número e o mesmo
  formato (`+CC-DDD-DDD-DDDD`, no padrão E.164) nos três.
- `serviceArea` (dentro de `location`) usa `PostalAddress` como tipo, com
  `addressLocality`/`addressRegion` de cada área atendida. Preencha uma
  entrada por cidade/região que o negócio atende, ou remova as entradas
  extras se atender só uma área.
- `sameAs` deve listar só perfis reais que existem e pertencem à empresa —
  não inclua rede social vazia ou de terceiro.
- `makesOffer` é opcional; remova o bloco inteiro se o negócio não quiser
  listar serviços aqui (a listagem detalhada de serviço costuma render
  melhor como `Service` na própria página do serviço, não só no schema
  institucional).

## Perguntas frequentes

**É gratuito?**
Sim, o template é código aberto sob licença MIT.

**Preciso de plugin de SEO para usar?**
Não. Funciona colado direto no `<head>` do tema, via um plugin de
inserção de código, ou dentro do bloco de HTML personalizado de
qualquer construtor de página.

**Esse JSON substitui o schema que meu plugin de SEO já gera?**
Depende. Se o seu plugin (Yoast, Rank Math etc.) já gera
`LocalBusiness`, colar este template também pode duplicar o dado —
nesse caso, use este arquivo só como referência para revisar o que o
plugin já gerou, em vez de publicar os dois.

## Limitações

Template genérico para `LocalBusiness`/`Organization`; não cobre
outros tipos de schema (`Product`, `Article`, `FAQPage`, `Review` etc.)
nem valida automaticamente — a validação é manual, pelas ferramentas
citadas acima.

## Autor

[Lucas Ferraz](https://lucasferraz.com) — especialista em SEO, criação de
sites e SEO para IA, fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com).

## Licença

MIT — ver [LICENSE](LICENSE).
