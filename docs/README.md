# 📚 Documentação do Archon

Bem-vindo à documentação do Archon! Este repositório contém toda a informação necessária para entender, contribuir e trabalhar com o projeto Archon.

## 📋 Índice

- [Sobre o Archon](#sobre-o-archon)
- [Estrutura da Documentação](#estrutura-da-documentação)
- [Começando Rápido](#começando-rápido)
- [Arquitetura](#arquitetura)
- [Desenvolvimento](#desenvolvimento)
- [API e MCP](#api-e-mcp)
- [Implantação](#implantação)
- [Contribuição](#contribuição)

## 🎯 Sobre o Archon

Archon é o centro de comando para assistentes de codificação AI. Ele combina:

- **Gestão de Conhecimento**: Rastreamento inteligente de documentação e código
- **MCP Server**: Interface Model Context Protocol para integração com clientes AI
- **Gestão de Projetos**: Sistema completo de tarefas e projetos
- **Integração AI**: Suporte para OpenAI, Gemini, Ollama e mais

### Principais Características

- 🧠 **Base de Conhecimento Inteligente**: Web crawling, processamento de documentos, busca vetorial
- 🔗 **Integração MCP**: Conecte-se com Claude Code, Cursor, Windsurf e outros
- 📋 **Gestão de Projetos**: Hierarquia de projetos, tarefas e documentos
- 🔄 **Colaboração em Tempo Real**: Atualizações ao vivo e progresso de operações
- 🏗️ **Microserviços**: Arquitetura escalável e resiliente

## 📁 Estrutura da Documentação

```
docs/
├── README.md                          # Este arquivo - índice principal
├── docs/                              # Documentação Docusaurus (existente)
│   ├── getting-started.mdx            # Visão geral e primeiros passos
│   ├── architecture.mdx               # Arquitetura do sistema
│   ├── api-reference.mdx              # Referência completa da API
│   ├── mcp-overview.mdx               # Visão geral do MCP
│   ├── mcp-tools.mdx                  # Ferramentas MCP disponíveis
│   ├── projects-overview.mdx          # Gestão de projetos
│   ├── knowledge-features.mdx         # Funcionalidades de conhecimento
│   ├── testing-*.mdx                  # Guias de teste
│   └── deployment.mdx                 # Guias de implantação
├── guides/                            # Guias adicionais (criar)
│   ├── knowledge-management.md        # Gestão de conhecimento avançada
│   ├── project-management.md          # Gestão de projetos e tarefas
│   ├── ai-integration.md              # Integração com modelos AI
│   ├── custom-agents.md               # Criando agentes personalizados
│   └── performance-optimization.md    # Otimização de performance
├── reference/                         # Referências técnicas (criar)
│   ├── commands.md                     # Referência de comandos Makefile
│   ├── environment-variables.md       # Variáveis de ambiente
│   ├── configuration-files.md         # Arquivos de configuração
│   ├── troubleshooting.md              # Guia de solução de problemas
│   └── glossary.md                    # Glossário de termos técnicos
└── development/                       # Guias de desenvolvimento (criar)
    ├── setup.md                       # Configuração do ambiente de dev
    ├── frontend.md                    # Desenvolvimento frontend (React)
    ├── backend.md                     # Desenvolvimento backend (Python)
    ├── testing.md                     # Estratégias e guias de teste
    ├── debugging.md                   # Técnicas de debugging
    └── workflows.md                   # Fluxos de trabalho comuns
```

## 🚀 Começando Rápido

### Pré-requisitos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Node.js 18+](https://nodejs.org/)
- [Supabase](https://supabase.com/) (nuvem ou local)
- [OpenAI API key](https://platform.openai.com/api-keys)

### Instalação Rápida

```bash
# Clone o repositório
git clone https://github.com/coleam00/archon.git
cd archon

# Configure o ambiente
cp .env.example .env
# Edite .env com suas credenciais Supabase e API keys

# Inicie os serviços
docker compose up --build -d

# Acesse a interface web
open http://localhost:3737
```

### Primeiros Passos

1. **Configure seu provedor AI**: Adicione sua OpenAI API key na interface
2. **Adicione conhecimento**: Faça upload de documentos ou faça crawling de sites
3. **Crie um projeto**: Organize seu trabalho com projetos e tarefas
4. **Conecte seu cliente AI**: Use as configurações MCP para conectar com Claude Code

## 🏗️ Arquitetura

### Visão Geral

O Archon usa uma arquitetura de microserviços verdadeira:

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend UI   │    │  Server (API)   │    │   MCP Server    │    │ Agents Service  │
│                 │    │                 │    │                 │    │                 │
│  React + Vite   │◄──►│    FastAPI +    │◄──►│    Lightweight  │◄──►│   PydanticAI    │
│  Port 3737      │    │    SocketIO     │    │    HTTP Wrapper │    │   Port 8052     │
│                 │    │    Port 8181    │    │    Port 8051    │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘    └─────────────────┘
         │                        │                        │                        │
         └────────────────────────┼────────────────────────┼────────────────────────┘
                                  │                        │
                         ┌─────────────────┐               │
                         │    Database     │               │
                         │                 │               │
                         │    Supabase     │◄──────────────┘
                         │    PostgreSQL   │
                         │    PGVector     │
                         └─────────────────┘
```

### Serviços Principais

| Serviço | Porta | Tecnologia | Responsabilidade |
|---------|-------|------------|------------------|
| **Frontend** | 3737 | React + Vite | Interface web e dashboard |
| **Server** | 8181 | FastAPI | Lógica de negócio e APIs |
| **MCP Server** | 8051 | Python | Interface MCP protocol |
| **Agents** | 8052 | PydanticAI | Operações AI/ML |

## 💻 Desenvolvimento

### Ambiente de Desenvolvimento

```bash
# Instale dependências
make install

# Modo híbrido (recomendado)
make dev        # Backend em Docker, frontend local

# Modo completo Docker
make dev-docker # Todos os serviços em Docker

# Testes e qualidade
make test       # Executar todos os testes
make lint       # Executar linters
make check      # Verificar ambiente
```

### Estrutura do Código

```
archon/
├── archon-ui-main/          # Frontend React
│   └── src/
│       ├── features/        # Arquitetura vertical slice
│       └── components/      # Componentes legados
├── python/src/              # Backend Python
│   ├── server/             # API principal
│   ├── mcp_server/         # Servidor MCP
│   └── agents/             # Serviço de agentes
├── migration/              # Migrações de banco de dados
└── docs/                   # Documentação (Docusaurus)
```

## 🔌 API e MCP

### MCP Tools Disponíveis

- `archon:perform_rag_query` - Busca na base de conhecimento
- `archon:search_code_examples` - Encontra snippets de código
- `archon:create_project` - Cria novo projeto
- `archon:list_projects` - Lista todos os projetos
- `archon:create_task` - Cria tarefa em projeto
- `archon:list_tasks` - Lista e filtra tarefas
- `archon:update_task` - Atualiza status/detalhes da tarefa

### Exemplo de Configuração MCP

Para conectar o Archon com um servidor PostgreSQL via MCP:

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["--yes", "pg-mcp-server", "--transport", "stdio"],
      "env": {
        "DATABASE_URL": "postgresql://postgres:postgres@localhost:5432/postgres"
      }
    }
  }
}
```

**Comando direto para teste:**
```bash
pg-mcp-server --transport=stdio
```

### Exemplos Adicionais de Configuração MCP

#### Obsidian Integration
```json
{
  "mcpServers": {
    "@fazer-ai/mcp-obsidian": {
      "command": "bunx",
      "args": [
        "@fazer-ai/mcp-obsidian@latest"
      ],
      "env": {
        "OBSIDIAN_API_KEY": "f65572864d09bfba93c445d20a0f91ad68e21b058724edfc13e1898dfd796c4d"
      }
    }
  }
}
```

#### YouTube Transcript
```json
{
  "mcpServers": {
    "youtube-transcript": {
      "command": "bunx",
      "args": [
        "-y",
        "@kimtaeyoon83/mcp-server-youtube-transcript"
      ]
    }
  }
}
```

### Configuração Completa com Todos os MCPs
```json
{
  "mcpServers": {
    "@fazer-ai/mcp-obsidian": {
      "command": "bunx",
      "args": [
        "@fazer-ai/mcp-obsidian@latest"
      ],
      "env": {
        "OBSIDIAN_API_KEY": "f65572864d09bfba93c445d20a0f91ad68e21b058724edfc13e1898dfd796c4d"
      }
    },
    "youtube-transcript": {
      "command": "bunx",
      "args": [
        "-y",
        "@kimtaeyoon83/mcp-server-youtube-transcript"
      ]
    }
  }
}
```

### Integração com Clientes AI

O Archon integra-se com:

- **Claude Code**: Via configuração MCP nativa
- **Cursor**: Via configuração MCP
- **Windsurf**: Via configuração MCP
- **Claude Desktop**: Via configuração MCP

## 🚀 Implantação

### Produção com Docker

```bash
# Construa e inicie todos os serviços
docker compose --profile full up -d

# Verifique os logs
docker compose logs -f archon-server
docker compose logs -f archon-mcp

# Monitoramento de saúde
curl http://localhost:8181/health
curl http://localhost:8051/health
```

### Variáveis de Ambiente Essenciais

```bash
# Banco de dados
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_KEY=your-service-key

# Configuração (opcional)
LOG_LEVEL=INFO
ARCHON_SERVER_PORT=8181
ARCHON_MCP_PORT=8051
ARCHON_UI_PORT=3737
```

## 📖 Documentação Docusaurus

Este projeto também inclui documentação detalhada em Docusaurus:

### Iniciar Documentação Local

```bash
# Navegue para o diretório de documentação
cd docs

# Instale dependências
yarn

# Inicie servidor de desenvolvimento
yarn start
```

Acesse: http://localhost:3838

### Estrutura da Documentação Docusaurus

- **getting-started.mdx**: Visão geral e primeiros passos
- **architecture.mdx**: Arquitetura detalhada do sistema
- **api-reference.mdx**: Referência completa da API REST
- **mcp-overview.mdx**: Visão geral do Model Context Protocol
- **mcp-tools.mdx**: Documentação das ferramentas MCP
- **projects-overview.mdx**: Sistema de gestão de projetos
- **knowledge-features.mdx**: Funcionalidades de conhecimento
- **testing-*.mdx**: Guias completos de teste
- **deployment.mdx**: Guias de implantação

## 🤝 Contribuição

### Como Contribuir

1. **Fork o repositório**
2. **Crie uma branch feature**: `git checkout -b feature/amazing-feature`
3. **Faça suas alterações**: Siga os padrões de código
4. **Execute testes**: `make test`
5. **Abra um Pull Request**: Descreva suas alterações

### Diretrizes

- Use [Conventional Commits](https://www.conventionalcommits.org/)
- Siga os padrões de código estabelecidos
- Inclua testes para novas funcionalidades
- Atualize a documentação quando necessário

## 📚 Recursos Adicionais

- [GitHub Repository](https://github.com/coleam00/Archon)
- [Documentação Docusaurus](http://localhost:3838) (quando em execução)
- [GitHub Discussions](https://github.com/coleam00/Archon/discussions)
- [Contributing Guide](../CONTRIBUTING.md)

## 🆘 Suporte

Encontrou um problema? Verifique:

1. [Guia de Solução de Problemas](docs/docs/troubleshooting.mdx)
2. [FAQ](docs/docs/faq.mdx)
3. [GitHub Issues](https://github.com/coleam00/Archon/issues)
4. [GitHub Discussions](https://github.com/coleam00/Archon/discussions)

---

**Archon Community License v1.2** - Veja o arquivo [LICENSE](../LICENSE) para detalhes.

Esta documentação está em constante evolução. Contribuições são bem-vindas! 🚀
