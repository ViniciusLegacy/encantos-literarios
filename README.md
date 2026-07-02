# Encantos Literários — Landing Page

Landing page fictícia de um clube de assinatura de livros chamado **Encantos Literários**. O projeto foi desenvolvido como estudo e prática de **CSS Animations**, explorando diferentes técnicas de animação puramente com CSS.

## Sobre o projeto

A página simula o site de um serviço de assinatura mensal que envia kits literários surpresa. O tema é místico/fantasia, com uma paleta em tons de roxo e azul escuro.

As seções da página são:

- **Hero** — título e subtítulo com fade-in ao carregar
- **Hero Text** — parágrafo com animação ativada por scroll (`animation-timeline: view()`), com efeito de hover que revela imagens e destaca trechos do texto em sequência
- **Kit Mensal** — elementos do kit (marcadores de página, broche) que entram animados conforme o usuário rola a página
- **Preços** — três planos de assinatura; no desktop os cards laterais entram com animação de scroll e há micro-interações de hover nos cards e botões
- **Footer** — links e redes sociais

## Conceitos de CSS praticados

| Técnica | Onde é usada |
|---|---|
| `@keyframes` + `animation` | Fade-in do hero, slide dos elementos do kit e dos cards de preço |
| `animation-timeline: view()` | Animações ativadas por scroll (hero-text, bookmarks, cards no desktop) |
| `transition` | Hover dos botões (efeito ripple), hover dos cards, micro-rotação das estrelas |
| `::before` + `scale` | Efeito ripple nos botões de assinatura |
| `animation-delay` | Stagger no texto do hero e nas imagens do hover |
| `filter: blur()` | Efeitos de brilho/glow de fundo |
| `scroll-snap` | Carrossel de cards no mobile |
| CSS nesting | Organização dos estilos por seção |
| `:has()` | Interação entre cards no hover (desktop) |
| Media queries | Layout responsivo mobile-first (`width >= 80em`) |

## Estrutura do projeto

```
lp-book-club/
├── index.html
├── assets/
│   ├── icons/          # SVGs (logo, estrelas, setas, redes sociais)
│   └── images/         # Imagens do kit, backgrounds e ilustrações
└── styles/
    ├── index.css       # Importa todos os outros arquivos CSS
    ├── global.css      # Reset, variáveis (cores e tipografia), estilos base
    ├── header.css      # Cabeçalho
    ├── hero.css        # Seções hero e hero-text (com animações de scroll e hover)
    ├── bookmark.css    # Seção do kit mensal (animações de scroll dos itens)
    ├── price.css       # Seção de preços (animações dos cards, ripple, hover)
    └── footer.css      # Rodapé
```

## Tecnologias

- HTML5
- CSS3 (sem JavaScript, sem frameworks)
- Google Fonts — [Raleway](https://fonts.google.com/specimen/Raleway)

## Como rodar

O projeto é estático (apenas HTML e CSS), então basta abrir o `index.html` no navegador. A forma recomendada é usar a extensão **Live Server** do VS Code:

1. Abra a pasta do projeto no VS Code
2. Clique com o botão direito em `index.html`
3. Selecione **"Open with Live Server"**

A página abrirá em `http://127.0.0.1:5500` (ou porta similar) com hot reload automático.

> Algumas animações de scroll (`animation-timeline: view()`) requerem um navegador moderno com suporte a Scroll-driven Animations — Chrome 115+ ou Edge 115+. Firefox requer a flag `layout.css.scroll-driven-animations.enabled` ativada em `about:config`.
