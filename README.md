# Aldem Gestão Estratégica — site

Site estático em HTML, CSS e JavaScript puros (sem Node, sem npm).
Publicado na Vercel a partir da branch `main` do GitHub, no endereço https://www.aldemgestao.com.br

## Estrutura

```
index.html                 página inicial (todas as seções)
criacao-de-sites/          GERADO: índice e uma página por cidade (não editar à mão)
_ferramentas/gerar-cidades.py   gera as páginas de cidade, sitemap.xml e robots.txt
assets/css/                styles, effects, gestao, light, tema, servicos, contato, cidade
assets/js/                 script.js, effects.js, gestao.js, tema.js
assets/img/                logos, ícones e portfolio/ (capas dos projetos)
favicon.ico                ícone da aba e do Google
manifest.webmanifest       atalho no celular
google09cc88aa8869584d.html   verificação do Google Search Console (não apagar)
```

Os CSS são carregados nessa ordem, e o que vem depois vale mais:
`styles → effects → gestao → light → tema → servicos → contato`.
A maior parte dos ajustes recentes está em `tema.css`, `servicos.css` e `contato.css`.
`cidade.css` é usado só pelo índice de cidades.

## Seções da página inicial

| Ordem | Seção | id |
|---|---|---|
| 1 | Primeira tela | `inicio` |
| 2 | Gestão externa (Site institucional, Landing page) | `servicos` |
| 3 | Gestão interna (Aplicativo e automação, Painel de indicadores) | `servicos-int` |
| 4 | Portfólio | `projetos` |
| 5 | Método PDCA (linha do tempo) | `como-trabalhamos` |
| 6 | Sobre | `sobre` |
| 7 | Formulário de contato | `contato` |

No rodapé ficam os ícones de WhatsApp, Instagram e e-mail.

## Onde mudar

- **Textos, cartões de serviço e portfólio:** `index.html`.
- **Novo projeto no portfólio:** copie um bloco `<a class="pf-card">` e coloque a capa (1280×800) em `assets/img/portfolio/`.
- **WhatsApp:** número `5567996896426` nos links `wa.me` da `index.html`, em `assets/js/tema.js` (formulário)
  e em `_ferramentas/gerar-cidades.py`.
- **Formulário:** não envia sozinho. Abre o WhatsApp com a mensagem pronta (`assets/js/tema.js`).
- **Cidades e textos de cada cidade:** lista `CIDADES` em `_ferramentas/gerar-cidades.py`.

## Depois de editar a `index.html`: regerar as cidades

As páginas de cidade são cópias da página inicial com textos adaptados. Rode na pasta do projeto:

```
python _ferramentas/gerar-cidades.py https://www.aldemgestao.com.br
```

O gerador troca alguns textos da `index.html` pelo nome da cidade (tag e texto da primeira tela,
chamada do contato). Se mudar essas frases, confira uma página de cidade depois de gerar.

## Publicar

```
git add -A
git commit -m "o que mudou"
git push
```

A Vercel publica sozinha em poucos minutos. O repositório é público: não coloque senhas nem dados de clientes.

## Como abrir no computador

Abra `index.html` no navegador, ou use a extensão "Live Server" do VS Code.
Os ícones usam caminho a partir da raiz, então só aparecem no Live Server ou no site publicado.
