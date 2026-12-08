<div align="center">

# Vero Latte Gelato · redesign conceitual

![Demonstração do site: abertura da caixa, produtos, manifesto, catálogo e versão para celular](docs/media/demo.webp)

<sub>Vídeo em alta qualidade: [`docs/media/demo.mp4`](docs/media/demo.mp4)</sub>

<br />

![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Zod 4](https://img.shields.io/badge/Zod-4-3E67B1?logo=zod&logoColor=white)
![Sem biblioteca de animação](https://img.shields.io/badge/anima%C3%A7%C3%A3o-sem_bibliotecas-bfa760)

**[verolatte.vercel.app](https://verolatte.vercel.app)**

</div>

> **Redesign conceitual independente, não solicitado, sem vínculo ou aprovação da Vero Latte.**
> Projeto de portfólio de Matheus Bezerra. Marca, logotipo e fotos pertencem à Vero Latte.

---

## Sobre o projeto

Redesign da home da **Vero Latte Gelato**, gelateria artesanal premium de São Paulo. O conceito é
**"a caixa que abre"**: a embalagem rosa com picolés dourados, o objeto mais reconhecível da marca,
vira a abertura da página, e a mesma caixa se fecha no fim.

O site conversa com dois públicos ao mesmo tempo:

- **Na ficção**, o cliente da gelateria, que procura sabores, lojas, delivery e eventos;
- **Na prática**, quem avalia o portfólio: recrutadores e estúdios que medem design e front-end, e
  marcas de food e varejo premium.

Os princípios: ser honesto antes de impressionar (o aviso de conceito fica visível e nenhum fato é
inventado), poucos momentos de movimento com propósito e fluxos que funcionam de verdade.

## O que o site tem

| Rota                     | Conteúdo                                                                        |
| ------------------------ | ------------------------------------------------------------------------------- |
| `/`                      | Home completa, com as seções abaixo                                             |
| `/produtos`              | Catálogo com 33 itens do site oficial, filtro por categoria e modal de detalhes |
| `/entregas-e-reembolsos` | Política reproduzida do site oficial                                            |
| `/politica-de-cookies`   | Política reproduzida do site oficial                                            |

Seções da home:

| Seção            | Conteúdo                                                                    |
| ---------------- | --------------------------------------------------------------------------- |
| **Abertura**     | A caixa rosa que se abre e as frases oficiais da marca                      |
| **Produtos**     | Palito, bombons, Gran Gelato, massa e presentes, com atalho para o catálogo |
| **Ingredientes** | Matérias-primas e galeria de fotos                                          |
| **Manifesto**    | O texto da marca, estrofe a estrofe                                         |
| **História**     | A trajetória da fundadora                                                   |
| **Eventos**      | Como contratar o gelato para eventos, passo a passo                         |
| **Lojas**        | Unidades, horários e acesso ao delivery (iFood e Rappi)                     |
| **Contato**      | Formulário, WhatsApp, telefone, redes e cadastro de novidades               |
| **Fecho**        | A caixa se fecha, espelhando a abertura                                     |

- A faixa de aviso de conceito aparece **só na home**. As páginas internas usam um topo em pílula,
  no mesmo desenho do menu da home, com "Voltar ao início".
- As categorias da home levam a `/produtos?categoria=<id>` (`palito`, `bombons`, `gran-gelato`,
  `massa`, `presentes`), e o filtro mantém a URL em sincronia.

## Movimento e interação

Três momentos contam a história com movimento: a caixa, o manifesto e a vitrine de produtos. O
resto é contido. Não há biblioteca de animação: um único loop `requestAnimationFrame`
(`src/hooks/useScrollProgress.ts`), CSS e View Transitions nativas. Só `transform`, `opacity` e
`clip-path` são animados, e tudo respeita `prefers-reduced-motion`.

- **Abertura** em que a tampa da caixa se abre conforme a rolagem, e **fecho** em que as duas
  metades deslizam e se encontram atrás do rótulo;
- **Vitrine de produtos** com índice e foto em arco que troca de baixo para cima no desktop, e
  carrossel com _scroll-snap_ e indicadores em forma de picolé no celular;
- **Manifesto** preenchido estrofe a estrofe pela rolagem, com os versos em cascata;
- **Galeria de ingredientes** em trilho guiado pela rolagem;
- **Linha do tempo de eventos** em que a linha dourada se preenche e cada passo acende ao ser
  alcançado;
- **Fotos reveladas em arco** por `clip-path` ao entrar na tela;
- **Catálogo** em que a foto do card vira a foto do modal com uma View Transition.

Sem JavaScript ou com movimento reduzido, cada peça aparece já no estado final: caixa aberta no
topo, fechada no fim, passos acesos e modal sem transição.

## Fluxos reais

- **Delivery:** botões com o logo de cada app. Quando há mais de uma unidade, um modal pede a
  escolha antes de abrir o link;
- **Contato:** formulário validado com React Hook Form e Zod (e-mail, celular brasileiro, limite de
  caracteres), ao lado de WhatsApp e telefone. O envio é simulado, sem backend;
- **Celular:** menu em tela cheia e barra fixa com "Pedir delivery" e "Lojas", visível depois da
  abertura.

## Stack

- [Next.js 16](https://nextjs.org/) (App Router, páginas estáticas pré-renderizadas) e
  [React 19](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/) em modo estrito
- [Tailwind CSS 4](https://tailwindcss.com/), com cores, fontes, espaços e raios em tokens no `@theme`
- [React Hook Form](https://react-hook-form.com/) e [Zod](https://zod.dev/) nos formulários
- Fontes **Cinzel** (títulos) e **Nunito Sans** (texto), hospedadas pelo `next/font`
- pnpm, ESLint e Prettier

## Qualidade

- **Acessibilidade AA:** navegação por teclado, foco visível, link para pular ao conteúdo, modais e
  menu com foco preso, Esc para fechar e foco devolvido, `alt` descritivo e contraste conferido;
- **Responsivo:** layouts próprios para celular, tablet e desktop;
- **Desempenho:** páginas estáticas, imagens com `next/image`, leituras e escritas de layout
  separadas no loop de rolagem e componentes de servidor por padrão (`"use client"` só onde há
  interação);
- **Honestidade:** nada de números, depoimentos ou prêmios inventados. Pendências ficam marcadas com
  `TODO`, e a origem de cada foto está em `public/img/CREDITS.md`.

## Como rodar

Requisitos: Node.js 20.9 ou superior e pnpm.

```bash
pnpm install
pnpm dev
```

O site abre em `http://localhost:3000`.

| Comando          | O que faz                                                   |
| ---------------- | ----------------------------------------------------------- |
| `pnpm dev`       | Servidor de desenvolvimento                                 |
| `pnpm build`     | Build de produção                                           |
| `pnpm start`     | Serve o build de produção                                   |
| `pnpm lint`      | Verifica o código com o ESLint                              |
| `pnpm typecheck` | Verifica os tipos com o TypeScript                          |
| `pnpm format`    | Formata o código com o Prettier                             |
| `pnpm images`    | Baixa as imagens que faltam (`scripts/download-images.mjs`) |

### Variáveis de ambiente

| Variável               | Para que serve                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------ |
| `NEXT_PUBLIC_SITE_URL` | URL pública usada nos metadados e no Open Graph. Sem ela, vale a URL do deploy atual |

## Estrutura

```
src/
  app/          layout (fontes, metadados), home e páginas internas; globals.css com os tokens
  components/   uma seção ou peça por arquivo; ui/ guarda Button, Kicker, PageTop, Reveal…
  data/         todo o conteúdo: textos, produtos, lojas, horários, contatos, redes, imagens
  hooks/        useScrollProgress, useActiveSection, useInView, usePrefersReducedMotion
  lib/          utilitários (formatação e validação de celular)
  styles/       base.css (base, botões, rodapé) e sections.css (seções e movimento)
public/img/     fotos otimizadas, catálogo em produtos/ e CREDITS.md
scripts/        download e otimização das imagens do site oficial
design/         protótipo, handoff e capturas de referência
```

## Como trocar o conteúdo

Nada de texto fica nos componentes. Edite só `src/data/`:

| O quê                                                                 | Arquivo          |
| --------------------------------------------------------------------- | ---------------- |
| Aviso, menu, título e descrição do site                               | `site.ts`        |
| Horário, telefones, WhatsApp, redes, políticas, **links de delivery** | `contacts.ts`    |
| Abertura                                                              | `hero.ts`        |
| Produtos da home (categorias)                                         | `products.ts`    |
| Catálogo de `/produtos` (itens, filtros, textos do modal)             | `catalog.ts`     |
| Páginas de política                                                   | `policies.ts`    |
| Formulário de contato                                                 | `contactForm.ts` |
| Ingredientes e galeria                                                | `ingredients.ts` |
| Manifesto                                                             | `manifesto.ts`   |
| História                                                              | `story.ts`       |
| Eventos                                                               | `events.ts`      |
| Lojas                                                                 | `stores.ts`      |
| Formulário de novidades                                               | `newsletter.ts`  |
| Fecho                                                                 | `closing.ts`     |
| Imagens (imports)                                                     | `images.ts`      |

**Trocar uma foto:** coloque o arquivo em `public/img/`, importe-o em `src/data/images.ts`, use no
arquivo de dados certo e registre a origem em `public/img/CREDITS.md`. Fotos do Instagram ficam em
`public/img/instagram/`.

**Imagens do site oficial:** ficam listadas em `scripts/download-images.mjs`. `pnpm images` baixa só
o que falta (`--force` baixa tudo de novo), remove os metadados e limita o lado maior a 2400 px
(1200 px para `public/img/produtos/`).

## Documentos do projeto

- [`design/HANDOFF.md`](design/HANDOFF.md): fonte de verdade do conteúdo, contatos e comportamento;
- [`design/index.html`](design/index.html): protótipo de referência visual e de interação;
- [`PRODUCT.md`](PRODUCT.md): público, posicionamento, princípios e restrições;
- [`DESIGN.md`](DESIGN.md): paleta, tipografia e sistema de design;
- [`public/img/CREDITS.md`](public/img/CREDITS.md): origem de cada imagem.

## Publicação

Publicado na Vercel em **[verolatte.vercel.app](https://verolatte.vercel.app)**. Cada push no `main`
gera um deploy de produção, e outros branches geram prévias.

## Créditos

Projeto de portfólio de Matheus Bezerra, sem vínculo com a Vero Latte. A marca, o logotipo, as
fotografias e os textos oficiais pertencem à **Vero Latte Gelato**. As fontes Cinzel e Nunito Sans
são distribuídas sob a licença SIL Open Font License.
