# Notion-like Workspace Application

## Overview
This is a Notion-like workspace application built with React, TypeScript, Vite, and shadcn-ui. It features a sidebar navigation, workspace management, and a block-based editor interface.

## Project Architecture

### Tech Stack
- **Frontend Framework**: React 18.3.1 with TypeScript
- **Build Tool**: Vite 5.4.19
- **UI Components**: shadcn-ui (Radix UI components)
- **Styling**: Tailwind CSS with custom theming
- **Routing**: React Router DOM 6.30.1
- **State Management**: Zustand 5.0.8
- **Forms**: React Hook Form with Zod validation
- **Data Fetching**: TanStack Query (React Query) 5.83.0

### Project Structure
```
src/
├── components/
│   ├── notion/          # Notion-like editor components
│   │   ├── blocks/      # Block types (Callout, Code, Image, Toggle, Video)
│   │   ├── Block.tsx
│   │   ├── BlockMenu.tsx
│   │   ├── BlockWrapper.tsx  # Shared wrapper for drag-and-drop and add-block functionality
│   │   ├── DatabaseView.tsx
│   │   ├── Editor.tsx
│   │   ├── NotionLayout.tsx
│   │   ├── Sidebar.tsx
│   │   └── Topbar.tsx
│   └── ui/              # shadcn-ui components
├── hooks/               # Custom React hooks
├── lib/                 # Utility functions
├── pages/               # Page components
│   ├── Index.tsx
│   └── NotFound.tsx
├── stores/              # Zustand stores
│   └── notionStore.ts
└── types/               # TypeScript type definitions
    └── notion.ts
```

## Development Setup

### Running Locally
The project is configured to run on port 5000 with the Vite dev server:
```bash
npm install
npm run dev
```

### Build Commands
- `npm run build` - Production build
- `npm run build:dev` - Development build
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Replit Configuration

### Workflow
- **Name**: Start application
- **Command**: `npm run dev`
- **Port**: 5000 (configured for Replit's webview)
- **Host**: 0.0.0.0 (allows access through Replit's proxy)
- **Allowed Hosts**: true (critical for Replit proxy compatibility)

### Deployment
- **Target**: Autoscale (stateless frontend)
- **Build**: `npm run build`
- **Run**: `npm start` (runs `vite preview --host 0.0.0.0 --port 5000`)

## Recent Changes

### October 1, 2025 - GitHub Import Setup Complete
- Successfully imported GitHub repository to Replit
- Verified Vite configuration (port 5000, host 0.0.0.0, allowedHosts: true) ✓
- Installed all npm dependencies (385 packages) ✓
- Configured "Start application" workflow with `npm run dev` on port 5000 ✓
- Set up autoscale deployment with build command `npm run build` and run command `npm start` ✓
- Application tested and running successfully with Notion-like workspace interface ✓
- All LSP diagnostics resolved ✓

### October 2, 2025 (Latest) - Database Com Todas as Configurações
- **HEADER COMPLETO DO DATABASE** - Igual às páginas do Notion:
  - ✅ Botão **Compartilhar** - Copia link do database
  - ✅ Botão **Favoritos** (estrela) - Marca/desmarca database como favorito
  - ✅ Menu **Três Pontinhos** (⋮) com todas as opções:
    - Adicionar/Remover capa
    - Adicionar dados de exemplo (6 linhas de teste)
    - Copiar link
    - Duplicar database (em desenvolvimento)
    - Deletar database (com confirmação)
    - Limpar filtros/ordenações
    - Bloquear/desbloquear database
    - Exportar como CSV
    - Exportar como JSON

- **DADOS DE EXEMPLO** - Botão para popular database:
  - Adiciona 6 linhas de exemplo automaticamente
  - Útil para testar gráficos e visualizações
  - Dados: Janeiro(65), Fevereiro(59), Março(80), Abril(81), Maio(56), Junho(55)

- **BLOQUEIO DE DATABASE** - Controle completo:
  - Bloquear database para prevenir edições
  - Funciona em todas as 10 visualizações
  - Indicador visual quando bloqueado

### October 1, 2025 - Database 100% Completo
- **10 VISUALIZAÇÕES IMPLEMENTADAS** - Database agora tem 100% das visualizações do Notion:
  1. ✅ Tabela - Grid tradicional editável com múltiplos tipos de campos
  2. ✅ Quadro/Kanban - Cards organizados por status em colunas
  3. ✅ Galeria - Cards visuais com imagens em layout grid responsivo
  4. ✅ Lista - Visualização horizontal compacta
  5. ✅ Calendário - Visualização mensal com eventos por dia
  6. ✅ Timeline - Linha do tempo cronológica com eventos datados
  7. ✅ **NOVO: Gráfico** - 5 tipos de gráficos (barra, linha, pizza, área, rosca) com Recharts
  8. ✅ **NOVO: Feed** - Estilo rede social com avatar, data e interações
  9. ✅ **NOVO: Mapa** - Localização geográfica com integração Google Maps
  10. ✅ **NOVO: Formulário** - Coleta de dados com preview e configurações

- **10 TIPOS DE CAMPOS** - Todos os tipos de propriedades suportados:
  - text, number, select, multi-select, date, checkbox, url, email, phone, location

- **ÍCONE, CAPA E DESCRIÇÃO** - Personalização completa do database:
  - Adicionar emoji como ícone
  - Adicionar imagem de capa (URL)
  - Adicionar descrição explicativa

- **GERENCIAMENTO DE PROPRIEDADES** - CRUD completo de campos:
  - Adicionar novas propriedades dinamicamente
  - Editar nome e tipo de campos existentes
  - Configurar opções para campos select/multi-select
  - Deletar campos (com confirmação se último campo)

- **RECURSOS AVANÇADOS MANTIDOS**:
  - Filtros: 12 condições de filtro diferentes
  - Ordenação: Múltiplas ordenações simultâneas
  - Suporte a modo bloqueado (locked)
  - Todas as visualizações respondem a filtros e ordenação

- **Database Block Fixes**: Corrected database block creation to properly create Database objects
  - Fixed both slash menu ("/") and plus button ("+") flows
  - Database types now correctly use addDatabase() and updateDatabase()
  - Both Block.tsx and BlockWrapper.tsx handle database creation properly
- **Menu Improvements**: 
  - Plus button ("+") now opens full block menu with all 32 block types
  - Removed unimplemented "column" block type from menu
  - Menu shows all categories: Basic, Inline, Media, Embeds, Database, Advanced
- **Security Enhancement**: Added isValidUrl() helper function in utils.ts
  - Validates URLs to allow only http/https protocols
  - Prevents javascript: and data: URI injection
  - Ready for use across all URL-based blocks
- **Expanded Block Menu**: Implemented complete Notion-style block menu with 32 block types
  - Organized blocks into 6 categories: Basic, Inline, Media, Embeds, Database, Advanced
  - Added new block types: page, link_to_page, breadcrumb, table_of_contents, template, synced_block, embed, pdf
  - Enhanced keyword search for better discoverability
- **New Block Components**: Created 8 new block components
  - PageBlock: Create sub-pages inline
  - LinkToPageBlock: Internal page references
  - BreadcrumbBlock: Navigation breadcrumbs showing page hierarchy
  - TableOfContentsBlock: Auto-generated table of contents from headings
  - TemplateBlock: Reusable content templates
  - SyncedBlock: Content synchronized across locations
  - EmbedBlock: Generic external content embedding with security sandbox
  - PdfBlock: PDF document embedding with security sandbox
- **Security Improvements**: Added iframe sandboxing and referrer policy to embed/pdf blocks
- Implemented Notion-style drag-and-drop functionality for reordering blocks
- Added inline "+" buttons to insert new blocks between existing ones
- Created BlockWrapper component for consistent drag-and-drop UI across all block types
- Enhanced store with addBlockAfter() and reorderBlocks() functions
- Added visual feedback during drag operations with tooltips ("Arraste para mover")
- All block types now support drag-and-drop (text, headings, callouts, toggles, images, videos, code, etc.)

### October 1, 2025
- Completed GitHub import setup for Replit environment
- Verified Vite configuration (port 5000, host 0.0.0.0, allowedHosts: true)
- Installed all npm dependencies
- Set up "Start application" workflow with webview output on port 5000
- Added `start` script for production deployment
- Configured autoscale deployment with build and start commands
- Tested and verified application is running correctly

### September 30, 2025
- Configured Vite to work with Replit environment
- Changed server port from 8080 to 5000
- Updated host configuration to 0.0.0.0 for Replit proxy compatibility
- Set up workflow for development server
- Configured deployment settings for production

## Key Features

### ✨ Editor Notion-like Completo
- **Editor baseado em blocos** similar ao Notion
- **Barra lateral** com navegação e gerenciamento de workspace

### 🎯 Funcionalidades Principais (Como no Notion)

#### 1. **Menu de Blocos Completo** (32 tipos de blocos em 6 categorias)
   - **Blocos Básicos (11):** texto, títulos (h1-h3), listas (marcadores, numerada, tarefas), toggle, citação, divisor, callout
   - **Inline (2):** página, link para página
   - **Mídia (6):** imagem, vídeo, áudio, arquivo, código, equação
   - **Embeds (3):** bookmark, embed, pdf
   - **Database (10):** tabela, quadro (kanban), galeria, lista, calendário, timeline, gráfico, feed, mapa, formulário
   - **Avançado (4):** breadcrumb, sumário, template, bloco sincronizado

#### 2. **Drag-and-Drop** (Arrastar e Soltar)
   - Ícone ⋮⋮ (seis pontos) aparece ao passar o mouse sobre o bloco
   - Clique e arraste para reordenar blocos
   - Feedback visual durante o arrasto (opacidade e borda azul)
   - Tooltip "Arraste para mover"

#### 3. **Botão + para Adicionar Blocos**
   - Ícone + aparece ao lado do ⋮⋮ no hover
   - Clique para abrir menu completo de blocos
   - Tooltip "Adicionar bloco"
   - Adiciona novo bloco logo após o bloco atual

#### 4. **Comandos de Barra** (/)
   - Digite "/" em qualquer bloco de texto para abrir o menu
   - Pesquisa inteligente com filtro por palavras-chave
   - Mesmos 32 tipos de blocos disponíveis

#### 5. **Atalhos de Markdown**
   - `#` + espaço → Título 1
   - `##` + espaço → Título 2
   - `###` + espaço → Título 3
   - `*` ou `-` + espaço → Lista com marcadores
   - `1.` + espaço → Lista numerada
   - `[]` + espaço → Lista de tarefas
   - `>` + espaço → Citação
   - ` ``` ` → Código
   - `---` → Divisor

#### 6. **Página Vazia Interativa**
   - Quando não há blocos, mostra área clicável
   - Clique para adicionar o primeiro bloco automaticamente
   - Mensagem: "Clique para adicionar o primeiro bloco ou digite '/' para ver comandos"

### 🎨 Design e UX
- Responsive design com Tailwind CSS
- Dark mode support (next-themes integration)
- Tooltips informativos em todas as ações
- Feedback visual durante drag operations
- Security-hardened embeds with iframe sandboxing
