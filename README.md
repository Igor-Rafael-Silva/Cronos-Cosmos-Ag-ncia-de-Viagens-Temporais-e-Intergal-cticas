# Cronos & Cosmos — Agência de Viagens Temporais e Intergalácticas

Página web landing page desenvolvida com **HTML5 semântico** e **CSS3 moderno (Flexbox, Grid e variáveis CSS)** para uma agência fictícia de viagens no tempo e no espaço.

## 🎯 Objetivo da Atividade

Praticar a construção de uma interface responsiva e estilizada aplicando boas práticas de estrutura semântica, layout moderno com Flexbox e CSS Grid, tipografia personalizada e transições suaves.

## ✨ Funcionalidades e Estrutura

- **Cabeçalho e Navegação (`<header>`, `<nav>`):** Logo da marca e menu horizontal alinhado com **Flexbox**, com barra fixa (`sticky`) e rolagem suave.
- **Seção Principal / Hero (`<section>`):** Chamada principal, subtítulo e botão de ação com efeito `:hover` e `transition`.
- **Vitrine de Cards (`<section>`, `<article>`):** Grade de **3 cards** lado a lado no desktop organizada com **CSS Grid** (`repeat(3, minmax(0, 1fr))`), contendo imagem, título, descrição, preço e botão de reserva.
- **Seção de Protocolo (`<section>`):** Destaque informativo sobre segurança temporal e retorno garantido.
- **Rodapé (`<footer>`):** Informações de contato fictícias, endereço setorial e créditos do projeto.
- **Responsividade:** Adaptação de layout em *breakpoints* de `900px` (2 colunas) e `600px` (1 coluna e navegação empilhada).

## 🎨 Identidade Visual

- **Tipografia (Google Fonts):** `Space Grotesk` (títulos e marca) e `Inter` (textos e navegação).
- **Paleta de Cores:**
  - Fundo principal: `#0B0E17`
  - Superfície / Cards: `#141928`
  - Destaque primário: `#7C5CFF`
  - Destaque secundário: `#00E5FF`
  - Texto principal: `#F4F6FB`
  - Texto secundário: `#A3AEC2`

## 📁 Estrutura de Arquivos

```text
cronos-e-cosmos/
├── index.html
├── style.css
└── README.md
