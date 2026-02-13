# Design System - Baseado no Seara Minha Receita

Este documento define as diretrizes de design, cores, tipografia e componentes para o desenvolvimento do aplicativo, inspirado na identidade visual da Seara Minha Receita.

> **Nota:** Devido a restrições técnicas de acesso direto ao site, este design system foi construído com base nas diretrizes oficiais da marca Seara (2024) e melhores práticas de UI para aplicativos de receitas.

## 1. Paleta de Cores

A identidade visual é vibrante, utilizando o laranja característico da marca como cor primária, complementado por tons neutros modernos.

### Cores da Marca

- **Primary Brand**: `#FA7743` (Laranja Seara - "Crusta") - Usado em botões principais, destaques, ícones ativos e links.
- **Secondary Brand**: `#D9531E` (Laranja Escuro) - Usado para estados de hover e elementos de ênfase.
- **Accent/Traffic Red**: `#E11D23` (Vermelho Seara) - Usado para promoções, erros ou notificações urgentes.

### Tons Neutros & Fundo

- **Background Page**: `#F9FAFB` (Cinza muito claro) - Fundo geral da aplicação para suavizar o contraste.
- **Background Surface**: `#FFFFFF` (Branco Puro) - Fundo de cards, modais e barras de navegação.
- **Text Primary**: `#1F2937` (Cinza Escuro) - Títulos e corpo de texto principal (quase preto para melhor leitura).
- **Text Secondary**: `#6B7280` (Cinza Médio) - Subtítulos, legendas e textos de apoio.
- **Border/Divider**: `#E5E7EB` (Cinza Claro) - Linhas divisórias e bordas sutis.

### Feedback

- **Success**: `#10B981` (Verde Esmeralda) - Toasts de sucesso ou confirmação.
- **Warning**: `#F59E0B` (Ambar) - Alertas não bloqueantes.
- **Error**: `#EF4444` (Vermelho) - Mensagens de erro em formulários.

## 2. Tipografia

A tipografia deve ser moderna, sem serifa (sans-serif), transmitindo limpeza e facilidade de leitura.

**Família de Fonte Recomendada**: `Outfit` (Google Fonts) ou `Inter`.

- A fonte `Outfit` possui uma geometria amigável que remete a marcas de alimentos modernas.
- Alternativa segura: `sans-serif` do sistema.

### Escala Tipográfica

- **Heading 1 (H1)**: 28px / Bold (700) / Altura de linha 1.2 - Títulos de páginas.
- **Heading 2 (H2)**: 24px / SemiBold (600) / Altura de linha 1.3 - Títulos de seções (ex: "Ingredientes").
- **Heading 3 (H3)**: 20px / Medium (500) / Altura de linha 1.4 - Títulos de cards.
- **Body Regular**: 16px / Regular (400) / Altura de linha 1.5 - Texto corrido (instruções de preparo).
- **Body Small**: 14px / Regular (400) / Altura de linha 1.5 - Legendas, tags, metadados.
- **Button Text**: 16px / SemiBold (600) - Texto de botões (caixa alta opcional, preferência normal).

## 3. Botões e Interações

Os elementos interativos devem ter um "feel" tátil e responsivo.

### Botão Primário

- **Background**: `#FA7743`
- **Texto**: `#FFFFFF`
- **Borda**: Nenhuma
- **Border Radius**: `8px` (Canto levemente arredondado, visual moderno) ou `30px` (Pílula - para ações muito destacadas).
- **Hover**: Escurecer para `#D9531E`.
- **Sombra**: `0 4px 6px -1px rgba(250, 119, 67, 0.2)` (Sombra suave colorida).

### Botão Secundário (Outline)

- **Background**: Transparente
- **Texto**: `#FA7743`
- **Borda**: `1px solid #FA7743`
- **Border Radius**: `8px`.
- **Hover**: Background `#FFF1eb` (Laranja muito pálido).

### Links de Texto

- **Cor**: `#FA7743`.
- **Hover**: Sublinhado.

## 4. Componentes UI

### Cards de Receita

- **Fundo**: `#FFFFFF`.
- **Borda**: `1px solid #E5E7EB`.
- **Border Radius**: `12px` ou `16px`.
- **Sombra**: `0 1px 3px rgba(0,0,0,0.1)` (Flat design, sombra mínima). No Hover: `0 10px 15px -3px rgba(0,0,0,0.1)`.
- **Conteúdo**: Imagem no topo (cover), Título em destaque, Tempo de preparo e Dificuldade com ícones pequenos e texto cinza secundário.

### Inputs de Formulário

- **Fundo**: `#F9FAFB`.
- **Borda**: `1px solid #D1D5DB`.
- **Border Radius**: `8px`.
- **Padding**: `12px 16px`.
- **Focus**: Borda `#FA7743` e anel de foco (ring) laranja suave.

### Badges / Tags

- Usados para categorias (ex: "Fácil", "Ave", "Lanche").
- **Fundo**: `#FFF7ED` (Laranja muito claro).
- **Texto**: `#FA7743`.
- **Border Radius**: `4px` ou `100px`.
- **Padding**: `2px 8px`.

## 5. Feedback e Notificações (Toasts)

Mensagens flutuantes que aparecem no topo ou canto inferior.

### Toast Padrão

- **Forma**: Retângulo com cantos arredondados (`8px`).
- **Sombra**: Elevada (`0 10px 15px rgba(0,0,0,0.1)`).
- **Animação**: Slide-in da direita ou do topo.
- **Ícones**: Uso de ícones de check (sucesso) ou exclamação (erro).

## 6. Espaçamento e Grid

- **Grid System**: Grid flexível de 12 colunas.
- **Container Máximo**: `1200px` centralizado.
- **Unidade Base**: `4px` (Tailwind scale).
  - Espaçamento pequeno: `8px`, `12px`.
  - Espaçamento padrão: `16px`, `24px`.
  - Espaçamento seção: `48px`, `64px`.

## 7. Ícones

- Estilo de linha (outline) com traço médio (`1.5px` ou `2px`).
- Cantos arredondados nos ícones.
- Biblioteca sugerida: `Lucide React` ou `Heroicons`.

---

## Instruções para Implementação CSS (Exemplo de Variáveis)

```css
:root {
  --color-primary: #fa7743;
  --color-primary-dark: #d9531e;
  --color-text-main: #1f2937;
  --color-text-muted: #6b7280;
  --color-bg-body: #f9fafb;
  --color-bg-surface: #ffffff;
  --radius-card: 16px;
  --radius-btn: 8px;
  --font-family-base: "Outfit", sans-serif;
}
```
