# Contexto e Funcionalidades do Aplicativo de Receitas

Este documento serve como a fonte da verdade para o escopo, funcionalidades e diretrizes de design do projeto. Ele deve ser utilizado como contexto para qualquer nova implementação ou modificação.

## 1. Visão Geral

O aplicativo é um portal de receitas moderno, inspirado na identidade visual do site **Seara Minha Receita**. O objetivo é oferecer uma experiência de navegação fluida, visualmente atraente e focada na facilidade de leitura das instruções culinárias.

## 2. Stack Tecnológica

- **Framework**: Astro (focado em performance e conteúdo).
- **Estilização**: Vanilla CSS com variáveis para o Design System.
- **Gerenciamento de Conteúdo**: Markdown (.md) com Content Collections.
- **Ícones**: Lucide (ou SVGs personalizados seguindo o estilo Lucide).
- **Tipografia**: Outfit (via Google Fonts).

## 3. Funcionalidades Principais

### 3.1. Catálogo de Receitas (Home)

- Exibição de receitas em formato de cards.
- Cada card mostra: Título, Imagem, Tempo de Preparo, Dificuldade e Tags.
- Efeito de hover suave nos cards para interatividade.

### 3.2. Busca Inteligente

- Componente de busca interativo que filtra as receitas em tempo real.
- Permite encontrar receitas por nome, ingredientes ou categorias (tags).

### 3.3. Páginas de Detalhes da Receita

- Geradas dinamicamente a partir de arquivos Markdown.
- Estrutura clara:
  - Cabeçalho com informações principais (Tempo, Porções, Dificuldade).
  - Lista de ingredientes com marcadores personalizados.
  - Modo de preparo numerado e bem espaçado.
  - Imagem de destaque da receita.

### 3.4. Gestão de Conteúdo Simplificada

- Adição de novas receitas apenas criando arquivos `.md` na pasta `src/content/receitas/`.
- Suporte a metadados via Frontmatter (title, description, prepTime, cookTime, servings, difficulty, tags, ingredients, image).

## 4. Design System (Identidade Visual)

### 4.1. Cores

- **Primária**: `#FA7743` (Laranja Seara) - Usado para botões, destaques e ícones ativos.
- **Secundária**: `#D9531E` (Laranja Escuro) - Hover e estados de ênfase.
- **Fundo**: `#F9FAFB` (Cinza muito claro) para a página e `#FFFFFF` (Branco) para cards/superfícies.
- **Texto**: `#1F2937` (Principal) e `#6B7280` (Secundário/Apoio).

### 4.2. Elementos de UI

- **Border Radius**: Padrão de `12px` a `16px` para cards e `8px` para botões.
- **Sombra (Elevation)**: Sombras sutis (`0 4px 6px`) que aumentam no hover.
- **Badges**: Tags coloridas com fundo leve (`#FFF7ED`) para indicar categorias e dificuldade.

## 5. Fluxo de Desenvolvimento e Expansão

### Como adicionar uma receita manualmente:

1. Criar `nome-da-receita.md` em `src/content/receitas/`.
2. Preencher o Frontmatter com os campos obrigatórios.
3. Escrever o Modo de Preparo em Markdown logo abaixo.

### Como adicionar via Assistente de IA:

O projeto está configurado para que o assistente entenda o comando "Crie uma receita de [Nome]" e gere o arquivo Markdown seguindo exatamente os padrões definidos neste contexto.

## 6. Diretrizes de Implementação

- **Performance**: Manter o uso mínimo de JavaScript no cliente, aproveitando as "islas" do Astro apenas quando necessário (ex: componente de busca).
- **Responsividade**: O layout deve ser Mobile-First, garantindo que as receitas sejam fáceis de ler no celular dentro da cozinha.
- **Acessibilidade**: Garantir contraste adequado de cores e uso correto de tags semânticas (HTML5).
