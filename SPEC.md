# SPEC.md - Fluxo de Atendimento KaioBrl

## 1. Project Overview
- **Project name**: Fluxo de Atendimento KaioBrl
- **Type**: Single Page Application (SPA)
- **Core functionality**: Exibir um fluxograma interativo e animado do processo de atendimento de um desenvolvedor web freelancer
- **Target users**: Clientes potenciais que desejam contratar serviços de desenvolvimento web

## 2. UI/UX Specification

### Layout Structure
- **Header**: Logo "KaioBrl" com efeito neon, tagline
- **Hero Section**: Título principal com efeito glitch, call-to-action
- **Fluxo Section**: Diagrama de fluxo interativo com nós conectados
- **Services Section**: Cards de serviços oferecidos
- **Contact Section**: Formulário de contato
- **Footer**: Redes sociais e créditos

### Visual Design
- **Color Palette**:
  - Primary: `#0a0a0f` (fundo escuro)
  - Secondary: `#00ff88` (verde neon)
  - Accent: `#ff00ff` (magenta)
  - Highlight: `#00d4ff` (azul ciano)
  - Text: `#ffffff`
  - Muted: `#6b7280`

- **Typography**:
  - Headings: 'Orbitron', sans-serif
  - Body: 'Rajdhani', sans-serif
  - Monospace accents: 'JetBrains Mono', monospace

- **Spacing**: 8px base unit ( multiples: 16, 24, 32, 48, 64, 96)

- **Visual Effects**:
  - Glow effects em elementos neon
  - Linhas conectando os nós do fluxograma (SVG)
  - Efeitos de partículas no fundo
  - Transições suaves (300ms ease)
  - Hover states com scale e glow

### Components
1. **NodeButton**: Botões circulares do fluxograma com pulse animation
2. **FlowLine**: Linhas SVG conectando nós com animação de fluxo
3. **ServiceCard**: Cards com hover effect e ícones
4. **GlitchText**: Texto com efeito glitch
5. **ParticleBackground**: Canvas com partículas animadas

### Interactive Behaviors
- Nós do fluxograma clicáveis para expandir detalhes
- Animação de "follow" nas linhas ao clicar
- Scroll animations para revelar elementos
- Cursor customizado

## 3. Functionality Specification

### Core Features
1. **Fluxograma Interativo**:
   - 8 nós representando etapas do atendimento
   - Clicar em nó revela modal com detalhes
   - Linhas animadas mostrando conexão

2. **Etapas do Fluxo**:
   1. "Primeiro Contato" - Formulário/WhatsApp
   2. "Análise do Projeto" - Briefing técnico
   3. "Proposta Comercial" - Prazo e orçamento
   4. "Aprovação" - Contrato inicial
   5. "Desenvolvimento" - Codificação
   6. "Revisão" - Testes e ajustes
   7. "Entrega" - Deploy e documentação
   8. "Suporte Pós-venda" - Manutenção

3. **Seção de Serviços**:
   - Desenvolvimento Web
   - E-commerce
   - Landing Pages
   - Sistemas Customizados
   - Otimização SEO
   - Manutenção

4. **Formulário de Contato**:
   - Nome, Email, WhatsApp, Tipo de projeto, Mensagem

### User Interactions
- Scroll para revelar seções com animação
- Click em nós para expandir informação
- Hover em cards para efeitos visuais
- Form submission com feedback visual

## 4. Acceptance Criteria
- [x] Página carrega sem erros
- [x] Todos os 8 nós do fluxograma visíveis e interativos
- [x] Linhas conectando os nós com animação
- [x] Efeitos de partículas em background
- [x] Responsivo (mobile, tablet, desktop)
- [x] Animações suaves (60fps)
- [x] Cores exatamente como especificadas
- [x] Fontes carregadas corretamente
- [x] Modal abre ao clicar nos nós
- [x] Formulário com validação visual