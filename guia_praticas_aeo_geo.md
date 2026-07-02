# Guia Completo de Implementação: AEO e GEO
## Todas as mudanças necessárias além do HTML

---

## PARTE 1 — Checklist de Boas Práticas no HTML

### Dentro do `<head>`

1. **Title tag em formato de pergunta**
   Escreva o título como uma pergunta que seu cliente faria a uma IA.
   Em vez de "Contabilidade para MEI", use "O que um MEI precisa saber sobre contabilidade?"

2. **Meta description com resposta direta**
   A descrição deve responder a pergunta do título em 1 ou 2 frases. Evite chamadas de ação como "entre em contato". As IAs usam esse campo como trecho de resumo.

3. **Meta de autor com nome e cargo**
   Adicione `<meta name="author" content="Nome, Cargo">`. Conteúdo sem autor identificável é tratado com menos confiança pelos modelos.

4. **Datas de publicação e de última atualização**
   Inclua `<meta name="date">` e `<meta name="last-modified">`. Conteúdo sem data é tratado como possivelmente desatualizado e citado menos.

5. **Meta robots com parâmetros ampliados**
   Use `max-snippet:-1` e `max-image-preview:large` para garantir que as IAs possam capturar o conteúdo completo, não apenas um trecho limitado.

6. **Open Graph (og:title, og:description, og:type, article:published_time)**
   O Bing Chat, o LinkedIn AI e ferramentas que indexam redes sociais utilizam os dados de Open Graph para enriquecer as respostas geradas.

7. **Schema Markup — Article**
   Identifica o autor, a data de publicação e o tema do conteúdo em formato estruturado que a IA lê antes de qualquer CSS ou layout visual.

8. **Schema Markup — FAQPage**
   Marca cada pergunta e resposta do site com o tipo Question/Answer do Schema.org. É o elemento mais direto para citação: as IAs extraem cada Q&A e os usam como base da resposta.

9. **Schema Markup — HowTo**
   Marca tutoriais com passos numerados. O Perplexity e o Google AI Overviews exibem os steps como lista diretamente na resposta ao usuário.

10. **Schema Markup — Organization**
    Registra as credenciais da empresa (nome, fundação, presença em outras plataformas) para que as IAs reconheçam o site como uma fonte com identidade verificável.

---

### Dentro do `<body>`

11. **Um único H1 com a pergunta principal da página**
    Cada página deve ter um único H1 que espelha o title tag. As IAs usam o H1 para entender do que a página trata antes de ler o restante.

12. **TL;DR (resumo) no primeiro parágrafo**
    Responda a pergunta principal logo na abertura da página. Os modelos de linguagem priorizam o início do conteúdo ao gerar respostas. Se a resposta estiver enterrada no quinto parágrafo, ela não será extraída.

13. **Data de atualização visível com a tag `<time>`**
    Use `<time datetime="2025-06-28">28 de junho de 2025</time>` no corpo da página. As IAs validam a consistência entre a data no HTML e nos metadados.

14. **H2 e H3 em formato de pergunta para cada seção**
    Cada subtítulo deve ser uma pergunta que o usuário faria. "Quanto custa um contador para MEI?" funciona. "Tabela de Preços" não funciona para AEO.

15. **Listas ordenadas para passos e procedimentos**
    Use `<ol>` sempre que houver uma sequência. As IAs identificam listas ordenadas como procedimentos e as extraem com mais frequência do que texto corrido.

16. **Tabelas com `<caption>` descritiva**
    Tabelas comparativas são o elemento mais frequentemente citado pelas IAs. O atributo `<caption>` é a "legenda" que a IA lê para entender o que a tabela representa. Não omita.

17. **Dados e estatísticas com fonte explícita no texto**
    Sempre que citar um número, indique a origem: "Segundo dados da Receita Federal (2024)...". Dados sem fonte são ignorados ou usados sem crédito ao seu site.

18. **FAQ marcada no HTML com Microdata do Schema.org**
    Além do JSON-LD no `<head>`, marque a seção de FAQ no corpo com `itemscope itemtype="https://schema.org/FAQPage"`. As IAs validam a consistência entre as duas fontes.

19. **Seção de referências com links para fontes primárias**
    Artigos com referências verificáveis (links para .gov.br, publicações científicas, relatórios de mercado) têm credibilidade mais alta nos modelos de linguagem.

---

## PARTE 2 — Mudanças Fora do HTML

### 📄 robots.txt — A porta de entrada das IAs

Esta é a mudança mais crítica e frequentemente ignorada. Sem permissão no robots.txt, nenhuma das práticas de HTML ou schema funciona: os robôs simplesmente não chegam ao conteúdo.

```
# Robôs de busca tradicionais (manter)
User-agent: Googlebot
Allow: /

User-agent: Bingbot
Allow: /

# ✅ NOVOS: Robôs das IAs de busca
User-agent: GPTBot
Allow: /

User-agent: Claude-Web
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Google-Extended
Allow: /

User-agent: cohere-ai
Allow: /

User-agent: anthropic-ai
Allow: /

# ✅ Se quiser bloquear apenas o uso para treinamento de modelos,
# mas permitir a citação em buscas, use:
# (específico para OpenAI — separa indexação de treinamento)
User-agent: GPTBot
Disallow: /dados-privados/
Allow: /
```

> ⚠️ Atenção: muitos CMS (WordPress, Webflow, Shopify) geram um robots.txt
> padrão que não menciona os novos bots. Verifique o seu em:
> https://seusite.com.br/robots.txt

---

### 🗺️ sitemap.xml — Mapa para os crawlers

Os robôs das IAs seguem o sitemap.xml para descobrir páginas. Um sitemap desatualizado faz com que páginas novas sejam ignoradas por semanas.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://seusite.com.br/guia-contabilidade-mei</loc>
    <!-- ✅ lastmod é essencial: indica quando o conteúdo foi atualizado -->
    <lastmod>2025-06-28</lastmod>
    <!-- ✅ changefreq ajuda os bots a decidirem com que frequência revisitar -->
    <changefreq>monthly</changefreq>
    <priority>0.9</priority>
  </url>
</urlset>
```

Boas práticas adicionais:
- Envie o sitemap para o Google Search Console e também para o Bing Webmaster Tools.
- Mantenha o `<lastmod>` sempre atualizado quando o conteúdo mudar.
- Exclua páginas de login, carrinho e páginas internas que não têm valor informativo.

---

### ⚡ Velocidade e Core Web Vitals — As IAs preferem sites rápidos

Os modelos que indexam a web em tempo real (como o Perplexity) têm timeout de leitura. Sites que demoram mais de 3 segundos para carregar são frequentemente ignorados ou indexados de forma incompleta.

Métricas mínimas recomendadas:
- LCP (Largest Contentful Paint): abaixo de 2,5 segundos
- FID / INP (interatividade): abaixo de 200ms
- CLS (estabilidade visual): abaixo de 0,1

Ações práticas:
- Comprima imagens para WebP e use o atributo `loading="lazy"` nas imagens que não estão acima da dobra.
- Use um CDN (Cloudflare, por exemplo) para distribuir o conteúdo geograficamente.
- Ative cache de servidor e minifique CSS/JS.

---

### 🔗 Link Building com foco em citação editorial

Para o GEO, a lógica muda: não se trata apenas de links de volta (backlinks). As IAs priorizam conteúdo que é **mencionado e referenciado por outras fontes confiáveis**.

O que fazer:
- Escreva artigos em parceria com portais do seu setor que linkam de volta para o seu conteúdo original.
- Publique dados proprietários (pesquisas, levantamentos, relatórios) que outros sites citem como fonte.
- Mantenha presença consistente em plataformas que as IAs indexam: LinkedIn, Wikipedia (se aplicável), portais de associações do setor.

> Dado relevante: 84% das citações geradas por IAs vêm de conteúdo editorial
> de terceiros que referencia o site original — não do próprio site.
> (Reporter Outreach, 2025)

---

### 🧩 Consistência de Identidade Online (Entity Building)

As IAs reconhecem marcas por "entidade" — um conjunto de informações consistentes espalhadas pela web que prova que a empresa existe e é confiável.

O que garantir:
- O nome da empresa, endereço e telefone (NAP) devem ser idênticos no site, no Google Meu Negócio, no LinkedIn e em qualquer diretório onde a empresa esteja listada.
- Crie ou reivindique o perfil da empresa no Google Knowledge Panel.
- Mantenha a página "Sobre" do site com informações detalhadas do fundador, história e área de atuação — as IAs usam essa página para validar a identidade da organização.

---

### 📊 Monitoramento — Como saber se está funcionando

Diferente do SEO tradicional (que tem posições rastreáveis), o GEO exige uma abordagem de monitoramento manual e contínua.

Métodos práticos:
1. Faça perguntas diretamente no ChatGPT, Perplexity e Gemini sobre temas do seu mercado e veja se o seu site é citado na resposta.
2. Use o operador de busca no Google: `site:seudominio.com.br` para ver quais páginas foram indexadas recentemente.
3. Configure alertas no Google Alerts com o nome da sua empresa e dos principais produtos para monitorar citações em outros sites.
4. Acompanhe o tráfego de referência no Google Analytics 4 para identificar se os cliques vindos de fontes de IA estão aumentando.

---

## Resumo: Prioridades de Implementação

| Prioridade | Ação | Impacto |
|---|---|---|
| 🔴 Crítico | Liberar bots no robots.txt | Sem isso, nada funciona |
| 🔴 Crítico | Adicionar FAQPage schema | Citação direta nas respostas das IAs |
| 🟠 Alto | Atualizar title tags para perguntas | Alinhamento semântico com queries de IA |
| 🟠 Alto | Adicionar TL;DR no início de cada artigo | Extração do conteúdo principal |
| 🟡 Médio | Publicar dados originais com fontes | Conteúdo citável e rastreável |
| 🟡 Médio | Atualizar sitemap com lastmod correto | Descoberta rápida de novo conteúdo |
| 🟢 Complementar | Entity building (NAP consistente) | Confiança de longo prazo nos modelos |
| 🟢 Complementar | Monitoramento manual nas IAs | Medir resultado e ajustar estratégia |
