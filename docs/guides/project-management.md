# 📋 Gestão de Projetos e Tarefas

Este guia cobre o sistema completo de gestão de projetos e tarefas do Archon, incluindo criação de projetos, gerenciamento de tarefas, integração com MCP e fluxos de trabalho.

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Conceitos Básicos](#conceitos-básicos)
- [Criação de Projetos](#criação-de-projetos)
- [Gestão de Tarefas](#gestão-de-tarefas)
- [Documentação de Projetos](#documentação-de-projetos)
- [Integração MCP](#integração-mcp)
- [Fluxos de Trabalho](#fluxos-de-trabalho)
- [Melhores Práticas](#melhores-práticas)

## 🎯 Visão Geral

O sistema de gestão de projetos do Archon combina organização hierárquica com inteligência artificial para criar um ambiente produtivo de desenvolvimento:

```
Projeto → Features → Stories → Tasks → Subtasks → Checklists
    ↓         ↓         ↓        ↓         ↓           ↓
 Visão   Funcionalidade  Requisito  Ação    Detalhe   Validação
```

### Benefícios Principais

- **Organização Estruturada**: Hierarquia clara de trabalho
- **Integração com Conhecimento**: Acesso direto à base de conhecimento
- **Automação com IA**: Geração assistida de projetos e tarefas
- **Colaboração em Tempo Real**: Atualizações sincronizadas
- **Integração MCP**: Trabalho colaborativo com assistentes AI

## 📚 Conceitos Básicos

### Hierarquia de Projetos

| Nível | Descrição | Exemplo |
|-------|------------|---------|
| **Projeto** | Iniciativa maior com objetivos claros | "Lançamento Novo Produto" |
| **Feature** | Funcionalidade principal do projeto | "Sistema de Autenticação" |
| **Story** | Requisito de usuário ou funcionalidade | "Como usuário, quero fazer login" |
| **Task** | Tarefa executável específica | "Implementar endpoint /login" |
| **Subtask** | Subdivisão de tarefas complexas | "Criar schema de validação" |
| **Checklist** | Itens de verificação | [ ] Testar com usuário teste |

### Status de Tarefas

| Status | Descrição | Próximo Status |
|--------|------------|---------------|
| **todo** | Tarefa planejada, não iniciada | doing |
| **doing** | Tarefa em andamento | review |
| **review** | Tarefa concluída, aguardando revisão | done |
| **done** | Tarefa concluída e aprovada | - |

### Assignees (Responsáveis)

| Responsável | Descrição | Uso |
|-------------|------------|-----|
| **User** | Tarefa manual para equipe humana | Desenvolvimento, design, revisão |
| **Archon** | Tarefa para o sistema Archon | Processamento de documentos, crawling |
| **AI IDE Agent** | Tarefa para assistentes de código | Geração de código, refatoração |
| **prp-executor** | Executor de Product Requirements | Análise de requisitos |
| **prp-validator** | Validador de requisitos | Validação de implementação |

## 🏗️ Criação de Projetos

### Criação Manual

#### Via Interface Web

```bash
# 1. Navegue para Projects
# 2. Clique em "New Project"
# 3. Preencha informações:
#    - Título: "Sistema de Autenticação"
#    - Descrição: "Implementar login, registro e gestão de usuários"
#    - GitHub Repo (opcional): https://github.com/usuario/projeto
# 4. Clique em "Create Project"
```

#### Via MCP Tool

```python
# Usando ferramenta MCP create_project
result = await mcp_client.call_tool("archon:create_project", {
    "title": "Sistema de Autenticação",
    "description": "Implementar login, registro e gestão de usuários",
    "github_repo": "https://github.com/usuario/projeto"
})

project_id = result["project_id"]
```

#### Via API REST

```python
import requests

response = requests.post(
    "http://localhost:8181/api/projects",
    json={
        "title": "Sistema de Autenticação",
        "description": "Implementar login, registro e gestão de usuários",
        "github_repo": "https://github.com/usuario/projeto"
    }
)

project = response.json()
```

### Criação Assistida por IA

O Archon pode gerar projetos automaticamente baseado em descrições:

```python
# Geração de projeto com IA
result = await mcp_client.call_tool("archon:create_project", {
    "title": "E-commerce Platform",
    "description": """
    Plataforma de e-commerce completa com:
    - Catálogo de produtos
    - Carrinho de compras
    - Pagamentos com Stripe
    - Gestão de pedidos
    - Painel administrativo
    """
})

# O Archon irá:
# 1. Analisar a descrição
# 2. Extrair features principais
# 3. Criar estrutura de tarefas
# 4. Gerar documentação inicial
# 5. Sugerir integrações
```

### Configuração de Projetos

```python
# Configurar features do projeto
await mcp_client.call_tool("archon:update_project", {
    "project_id": project_id,
    "features": {
        "authentication": {
            "status": "planned",
            "components": ["login", "register", "password-reset"]
        },
        "database": {
            "status": "in_progress",
            "schema": "users, sessions, profiles"
        },
        "api": {
            "status": "todo",
            "endpoints": 15
        }
    }
})
```

## 📝 Gestão de Tarefas

### Criação de Tarefas

#### Tarefa Simples

```python
# Criar tarefa básica
result = await mcp_client.call_tool("archon:create_task", {
    "project_id": project_id,
    "title": "Implementar endpoint de login",
    "description": """
    Criar endpoint POST /api/auth/login que:
    - Valida email e senha
    - Gera JWT token
    - Retorna user info e token
    - Lida com erros apropriadamente
    """,
    "assignee": "User",
    "task_order": 1,
    "feature": "authentication"
})

task_id = result["task_id"]
```

#### Tarefa com Contexto

```python
# Tarefa com fontes de conhecimento
result = await mcp_client.call_tool("archon:create_task", {
    "project_id": project_id,
    "title": "Implementar JWT authentication",
    "description": "Usar FastAPI e python-jose para JWT auth",
    "assignee": "User",
    "feature": "authentication",
    "sources": [
        {
            "url": "https://fastapi.tiangolo.com/tutorial/security/",
            "type": "documentation",
            "relevance": "Guia oficial de segurança FastAPI"
        },
        {
            "url": "docs/authentication/README.md",
            "type": "internal_docs",
            "relevance": "Documentação interna de auth"
        }
    ],
    "code_examples": [
        {
            "file": "src/auth/base.py",
            "function": "BaseAuthProvider",
            "purpose": "Classe base para provedores de auth"
        },
        {
            "file": "tests/auth/test_jwt.py",
            "function": "test_jwt_validation",
            "purpose": "Testes de validação JWT"
        }
    ]
})
```

### Gestão de Status

#### Fluxo de Status Natural

```python
# Atualizar status da tarefa
await mcp_client.call_tool("archon:update_task", {
    "task_id": task_id,
    "status": "doing"  # todo → doing
})

# Trabalhar na tarefa...
# Código, testes, etc.

await mcp_client.call_tool("archon:update_task", {
    "task_id": task_id,
    "status": "review"  # doing → review
})

# Após revisão
await mcp_client.call_tool("archon:update_task", {
    "task_id": task_id,
    "status": "done"  # review → done
})
```

#### Listagem e Filtragem

```python
# Listar tarefas com filtros
tasks = await mcp_client.call_tool("archon:list_tasks", {
    "filter_by": "status",
    "filter_value": "todo",
    "project_id": project_id,
    "include_closed": False
})

# Listar tarefas por assignee
ai_tasks = await mcp_client.call_tool("archon:list_tasks", {
    "filter_by": "assignee",
    "filter_value": "AI IDE Agent",
    "project_id": project_id
})

# Listar todas as tarefas do projeto
all_tasks = await mcp_client.call_tool("archon:list_tasks", {
    "project_id": project_id,
    "include_closed": True
})
```

### Organização Hierárquica

#### Tarefas com Subtarefas

```python
# Tarefa principal
main_task = await mcp_client.call_tool("archon:create_task", {
    "project_id": project_id,
    "title": "Implementar Sistema de Autenticação",
    "description": "Sistema completo de autenticação com múltiplos provedores",
    "assignee": "User",
    "feature": "authentication"
})

# Subtarefas
subtasks = [
    {
        "title": "Configurar banco de dados de usuários",
        "description": "Criar tabelas users, sessions, etc."
    },
    {
        "title": "Implementar registro de usuários",
        "description": "Endpoint POST /api/auth/register"
    },
    {
        "title": "Implementar login com JWT",
        "description": "Endpoint POST /api/auth/login"
    },
    {
        "title": "Adicionar OAuth2 (Google)",
        "description": "Integração com Google OAuth2"
    }
]

for subtask in subtasks:
    await mcp_client.call_tool("archon:create_task", {
        "project_id": project_id,
        "title": subtask["title"],
        "description": subtask["description"],
        "assignee": "User",
        "feature": "authentication"
    })
```

## 📄 Documentação de Projetos

### Criação de Documentos

```python
# Criar documento de requisitos
await mcp_client.call_tool("archon:create_document", {
    "project_id": project_id,
    "title": "Requisitos do Sistema de Autenticação",
    "document_type": "spec",
    "content": {
        "requirements": [
            {
                "id": "REQ-001",
                "title": "Registro de Usuário",
                "description": "Usuários devem poder se registrar com email e senha",
                "priority": "high"
            },
            {
                "id": "REQ-002", 
                "title": "Login Seguro",
                "description": "Login com JWT e refresh tokens",
                "priority": "high"
            }
        ],
        "authentication": {
            "methods": ["email_password", "oauth2_google"],
            "security": ["jwt", "rate_limiting", "password_hashing"]
        }
    },
    "tags": ["requirements", "authentication", "security"],
    "author": "Product Team"
})
```

### Versionamento de Documentos

```python
# Criar versão do documento
await mcp_client.call_tool("archon:create_version", {
    "project_id": project_id,
    "field_name": "docs",
    "content": [
        {
            "id": "doc-1",
            "title": "Requisitos do Sistema de Autenticação",
            "content": requirements_content
        }
    ],
    "change_summary": "Adicionados requisitos de OAuth2 e segurança",
    "document_id": "doc-1"
})
```

### Templates de Documentos

#### Especificação Técnica

```python
technical_spec_template = {
    "overview": "Visão geral da feature",
    "requirements": ["REQ-001", "REQ-002"],
    "architecture": {
        "components": ["AuthService", "Database", "API"],
        "flow": "sequence diagram"
    },
    "implementation": {
        "endpoints": ["/api/auth/login", "/api/auth/register"],
        "database": ["users", "sessions"],
        "external_deps": ["JWT library", "Email service"]
    },
    "testing": {
        "unit_tests": ["AuthService", "Validators"],
        "integration_tests": ["API endpoints"],
        "acceptance_criteria": ["User can login", "User can register"]
    }
}
```

#### Design Document

```python
design_doc_template = {
    "problem_statement": "Problema a ser resolvido",
    "goals": ["Objetivo 1", "Objetivo 2"],
    "solution": {
        "approach": "Abordagem técnica",
        "alternatives": ["Alternativa 1", "Alternativa 2"],
        "decision": "Decisão tomada e justificativa"
    },
    "impact": {
        "performance": "Impacto na performance",
        "security": "Impacto na segurança",
        "maintainability": "Impacto na manutenção"
    }
}
```

## 🔗 Integração MCP

### Trabalho Colaborativo com AI

O Archon permite que assistentes AI trabalhem em projetos humanos:

```python
# AI cria tarefas para humanos
await mcp_client.call_tool("archon:create_task", {
    "project_id": project_id,
    "title": "Implementar validação de email",
    "description": """
    Baseado na análise do código atual, precisamos adicionar validação de email:
    
    1. Usar regex para validar formato
    2. Verificar se email já existe
    3. Enviar email de verificação
    
    Veja: docs/authentication/email-validation.md
    """,
    "assignee": "User",
    "sources": [
        {
            "url": "docs/authentication/email-validation.md",
            "type": "internal_docs",
            "relevance": "Especificações de validação"
        }
    ]
})
```

### Auto-atribuição de Tarefas

```python
# AI pode pegar tarefas automaticamente
available_tasks = await mcp_client.call_tool("archon:list_tasks", {
    "filter_by": "status",
    "filter_value": "todo",
    "project_id": project_id
})

for task in available_tasks:
    if task["assignee"] == "AI IDE Agent" and task["feature"] == "documentation":
        # AI pega a tarefa
        await mcp_client.call_tool("archon:update_task", {
            "task_id": task["id"],
            "status": "doing"
        })
        
        # Executa a tarefa
        result = await generate_documentation(task["description"])
        
        # Marca como concluída
        await mcp_client.call_tool("archon:update_task", {
            "task_id": task["id"],
            "status": "done"
        })
```

### Sincronização com GitHub

```python
# Sincronizar tarefas com GitHub Issues
github_issues = await fetch_github_issues(repo_url)

for issue in github_issues:
    # Verificar se tarefa já existe
    existing_task = await find_task_by_github_id(issue["id"])
    
    if not existing_task:
        # Criar tarefa a partir da issue
        await mcp_client.call_tool("archon:create_task", {
            "project_id": project_id,
            "title": issue["title"],
            "description": issue["body"],
            "assignee": map_github_user_to_archon(issue["assignee"]),
            "sources": [
                {
                    "url": issue["html_url"],
                    "type": "github_issue",
                    "relevance": f"Issue #{issue['number']}"
                }
            ]
        })
```

## 🔄 Fluxos de Trabalho

### Fluxo de Desenvolvimento Padrão

```mermaid
graph TD
    A[Planejamento] --> B[Criação do Projeto]
    B --> C[Definição de Features]
    C --> C1[Criação de Stories]
    C1 --> D[Criação de Tasks]
    D --> E[Desenvolvimento]
    E --> F[Review]
    F --> G[Conclusão]
    
    E --> E1[AI Assistance]
    E1 --> E2[Code Generation]
    E1 --> E3[Documentation]
    
    F --> F1[AI Review]
    F1 --> F2[Code Analysis]
    F1 --> F3[Test Generation]
```

### Fluxo de AI-Assisted Development

```python
# Exemplo de fluxo com assistência AI
async def ai_assisted_workflow(project_description: str):
    # 1. Criar projeto com IA
    project = await create_ai_project(project_description)
    
    # 2. Deixar AI analisar e sugerir tarefas
    suggestions = await analyze_project_requirements(project)
    
    # 3. Human review e ajustes
    reviewed_tasks = await human_review(suggestions)
    
    # 4. AI pode pegar tarefas técnicas
    for task in reviewed_tasks:
        if task["assignee"] == "AI IDE Agent":
            await ai_execute_task(task)
    
    # 5. Human executa tarefas criativas
    # 6. AI pode ajudar com review e testes
    await ai_review_and_test(project)
```

### Fluxo de Documentação Contínua

```python
# Documentação gerada durante o desenvolvimento
async def continuous_documentation(task_id: str):
    # Ao iniciar tarefa
    await generate_task_documentation(task_id)
    
    # Durante desenvolvimento
    await update_code_examples(task_id)
    
    # Ao finalizar
    await generate_implementation_notes(task_id)
    
    # Review final
    await ai_review_documentation(task_id)
```

## 🎯 Melhores Práticas

### Para Criação de Projetos

1. **Objetivos Claros**: Defina metas específicas e mensuráveis
2. **Escopo Definido**: Limite o escopo para evitar feature creep
3. **Milestones**: Crie marcos importantes para acompanhamento
4. **Dependências**: Identifique dependências externas

### Para Gestão de Tarefas

1. **Tarefas Atômicas**: Cada tarefa deve ser uma unidade de trabalho completa
2. **Descrições Claras**: Inclua critérios de aceitação explícitos
3. **Contexto Adequado**: Adicione fontes de conhecimento relevantes
4. **Atribuição Correta**: Atribua ao responsável adequado (humano ou AI)

### Para Colaboração AI-Humano

1. **Complementaridade**: Use AI para tarefas repetitivas ou analíticas
2. **Supervisão Humana**: Humanos devem revisar trabalho de AI
3. **Contexto Compartilhado**: Mantenha contexto atualizado para ambos
4. **Feedback Contínuo**: Use resultados para melhorar colaboração futura

### Exemplo de Configuração Completa

```yaml
# Configuração de projeto ideal
project_config:
  name: "E-commerce Platform"
  description: "Plataforma completa de e-commerce"
  
  features:
    - name: "user_management"
      status: "in_progress"
      components: ["auth", "profiles", "permissions"]
      
    - name: "product_catalog"
      status: "planned"
      endpoints: 25
      
    - name: "shopping_cart"
      status: "todo"
      complexity: "medium"
  
  workflow:
    auto_assign_ai_tasks: true
    generate_documentation: true
    sync_with_github: true
    continuous_integration: true
  
  ai_assistance:
    code_generation: true
    documentation: true
    testing: true
    review: false  # Human review required
  
  monitoring:
    track_progress: true
    estimate_completion: true
    alert_bottlenecks: true
```

### Templates para Diferentes Tipos de Projetos

#### Projeto de Feature Única

```python
single_feature_template = {
    "title": "Implementar {feature}",
    "description": "Desenvolver {feature} do início ao fim",
    "tasks": [
        {
            "title": f"Analisar requisitos da {feature}",
            "assignee": "User"
        },
        {
            "title": f"Design da {feature}",
            "assignee": "User"
        },
        {
            "title": f"Implementar {feature}",
            "assignee": "User"
        },
        {
            "title": f"Testar {feature}",
            "assignee": "AI IDE Agent"
        },
        {
            "title": f"Documentar {feature}",
            "assignee": "AI IDE Agent"
        }
    ]
}
```

#### Projeto de Refatoração

```python
refactoring_template = {
    "title": "Refatorar {module}",
    "description": "Melhorar código e performance do módulo {module}",
    "tasks": [
        {
            "title": "Analisar código atual",
            "assignee": "AI IDE Agent",
            "sources": ["src/" + module]
        },
        {
            "title": "Identificar problemas de design",
            "assignee": "AI IDE Agent"
        },
        {
            "title": "Planejar refatoração",
            "assignee": "User"
        },
        {
            "title": "Implementar mudanças",
            "assignee": "User"
        },
        {
            "title": "Atualizar testes",
            "assignee": "AI IDE Agent"
        },
        {
            "title": "Validar performance",
            "assignee": "AI IDE Agent"
        }
    ]
}
```

## 📈 Monitoramento e Métricas

### Métricas de Projeto

- **Progresso**: Percentual de tarefas concluídas
- **Velocidade**: Tarefas concluídas por semana
- **Qualidade**: Taxa de bugs/retrabalho
- **Colaboração**: Interações humanas vs AI

### Alertas e Notificações

```python
# Configurar alertas de projeto
await setup_project_alerts(project_id, {
    "stalled_tasks": {
        "threshold": 7,  # dias
        "severity": "medium"
    },
    "overdue_tasks": {
        "threshold": 3,  # dias
        "severity": "high"
    },
    "ai_task_failures": {
        "threshold": 3,  # falhas consecutivas
        "severity": "medium"
    }
})
```

Esta documentação cobre o sistema completo de gestão de projetos e tarefas do Archon. Para informações específicas sobre API ou implementação, consulte as seções relevantes da documentação.