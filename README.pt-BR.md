[English](README.md) · **Português (Brasil)**

# Structured-Data-JSON-LD

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Template gratuito e de código aberto de dados estruturados (JSON-LD)
para `LocalBusiness`/`Organization`, pronto para preencher e colar no
`<head>` do site dentro de uma tag `<script type="application/ld+json">`.
Ele já vem com a estrutura completa de um negócio local, e você só
substitui os valores de exemplo pelos reais.

## Sumário

- [Contexto](#contexto)
- [Uso](#uso)
- [Campos que merecem atenção](#campos-que-merecem-atenção)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## Contexto

Escrever JSON-LD do zero é fácil de errar: campo obrigatório faltando,
`addressLocality` e `addressRegion` trocados, `@type` com a
capitalização errada. Este arquivo já vem com a estrutura completa de
um negócio local (nome, endereço, contato, horário, área de
atendimento, ofertas). Você só substitui os valores de exemplo pelos
reais.

## Uso

1. Abra `LocalBusiness.json` e substitua todo valor de exemplo
   (`YOUR COMPANY NAME`, `YOURURL.com`, `CITY`, `STATE`, o telefone de
   exemplo etc.) pelo dado real do seu negócio.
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
     outra ferramenta deste mesmo autor. Roda localmente, sem enviar
     dado nenhum para fora da sua máquina, e serve até antes de
     publicar a página.

## Campos que merecem atenção

- `addressLocality` é a **cidade**; `addressRegion` é o **estado**. É
  comum trocar os dois, então confira antes de publicar.
- `@id` já vem como `https://YOURURL.com/#LocalBusiness`. Troque
  `YOURURL.com` pelo domínio real. Um `@id` com a URL completa (em vez
  de só `#LocalBusiness`) evita ambiguidade se esse mesmo bloco for
  reaproveitado em mais de uma página.
- `telephone` aparece em três lugares (`telephone` principal,
  `contactPoint` e `location`). Mantenha o mesmo número e o mesmo
  formato (`+CC-DDD-DDD-DDDD`) nos três.
- `serviceArea` (dentro de `location`) usa `PostalAddress` como tipo,
  com `addressLocality` e `addressRegion` de cada área atendida.
  Preencha uma entrada por cidade ou região que o negócio atende, ou
  remova as entradas extras se atender só uma área.
- `sameAs` deve listar só perfis reais que existem e pertencem à
  empresa. Não inclua rede social vazia ou de terceiro.
- `makesOffer` é opcional. Remova o bloco inteiro se o negócio não
  quiser listar serviços aqui (a listagem detalhada de serviço costuma
  render melhor como `Service` na própria página do serviço, não só no
  schema institucional).

## Perguntas frequentes

**É gratuito?**
Sim, o template é código aberto sob licença MIT.

**Preciso de plugin de SEO para usar?**
Não. Funciona colado direto no `<head>` do tema, via um plugin de
inserção de código, ou dentro do bloco de HTML personalizado de
qualquer construtor de página.

**Esse JSON substitui o schema que meu plugin de SEO já gera?**
Depende. Se o seu plugin (Yoast, Rank Math etc.) já gera
`LocalBusiness`, colar este template também pode duplicar o dado.
Nesse caso, use este arquivo só como referência para revisar o que o
plugin já gerou, em vez de publicar os dois.

## Limitações

Template genérico para `LocalBusiness`/`Organization`. Não cobre outros
tipos de schema (`Product`, `Article`, `FAQPage`, `Review` etc.) nem
valida nada sozinho. A validação é manual, pelas ferramentas citadas
acima.

## Como contribuir

Relatos de erro e sugestões são bem-vindos pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/Structured-Data-JSON-LD/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com).

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
