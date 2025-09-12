# 🔗 Integração com Modelos AI

Este guia cobre a integração do Archon com diversos modelos de IA, incluindo OpenAI, Gemini, Ollama, e estratégias avançadas de uso.

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Modelos Suportados](#modelos-suportados)
- [Configuração de Provedores](#configuração-de-provedores)
- [Estratégias de Uso](#estratégias-de-uso)
- [Otimização de Custos](#otimização-de-custos)
- [Monitoramento de Performance](#monitoramento-de-performance)
- [Solução de Problemas](#solução-de-problemas)

## 🎯 Visão Geral

O Archon integra-se com múltiplos provedores de IA para oferecer flexibilidade e otimização:

```
Archon Core → Provider Interface → AI Model → Response Processing
     ↓              ↓                  ↓            ↓
  Sistema API    Configuração        Modelo        Formatação
  RAG/Projects   Chaves/Limites      Geração      Contexto
```

### Benefícios da Integração Múltipla

- **Redundância**: Múltiplos provedores para alta disponibilidade
- **Otimização de Custos**: Escolha do modelo mais econômico por tarefa
- **Especialização**: Modelos específicos para diferentes tipos de tarefas
- **Escalabilidade**: Balanceamento de carga entre provedores

## 🤖 Modelos Suportados

### OpenAI

#### Modelos Disponíveis

| Modelo | Descrição | Uso Recomendado | Custo (1K tokens) |
|--------|------------|-----------------|-------------------|
| **gpt-4o** | Mais recente, multimodal | Tarefas complexas, geração de código | $0.0050 |
| **gpt-4o-mini** | Versão econômica | Busca, classificação, tarefas simples | $0.00015 |
| **gpt-4-turbo** | Alta performance | Análise complexa, raciocínio | $0.0100 |
| **gpt-3.5-turbo** | Rápido e econômico | Tarefas simples, chatbots | $0.0005 |

#### Configuração

```python
# Configuração OpenAI no Archon
OPENAI_API_KEY=sk-your-api-key-here
OPENAI_MODEL=gpt-4o
OPENAI_MAX_TOKENS=4000
OPENAI_TEMPERATURE=0.7
```

### Google Gemini

#### Modelos Disponíveis

| Modelo | Descrição | Uso Recomendado | Custo (1K tokens) |
|--------|------------|-----------------|-------------------|
| **gemini-1.5-pro** | Multimodal, contexto longo | Análise de documentos, geração longa | $0.00125 |
| **gemini-1.5-flash** | Rápido e econômico | Tarefas rápidas, chat | $0.000075 |
| **gemini-1.0-pro** | Estável e confiável | Produção, tarefas críticas | $0.00250 |

#### Configuração

```python
# Configuração Gemini
GOOGLE_API_KEY=your-google-api-key
GEMINI_MODEL=gemini-1.5-pro
GEMINI_MAX_TOKENS=8192
GEMINI_TEMPERATURE=0.7
```

### Ollama (Local)

#### Modelos Populares

| Modelo | Descrição | Tamanho RAM | Uso Recomendado |
|--------|------------|-------------|-----------------|
| **llama3.1** | Equilibrado | 8GB | Geral, código |
| **codellama** | Especializado em código | 8GB | Geração de código |
| **mistral** | Rápido e eficiente | 8GB | Chat, tarefas simples |
| **phi3** | Pequeno e capaz | 4GB | Dispositivos limitados |

#### Configuração

```python
# Configuração Ollama
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.1
OLLAMA_MAX_TOKENS=2048
OLLAMA_TEMPERATURE=0.7
```

## ⚙️ Configuração de Provedores

### Configuração via Interface Web

```bash
# 1. Acesse http://localhost:3737
# 2. Vá para Settings → AI Providers
# 3. Configure cada provedor:
#    - OpenAI: Adicione API key
#    - Gemini: Adicione API key  
#    - Ollama: Configure URL local
# 4. Teste conexão para cada provedor
# 5. Defina provedor padrão
```

### Configuração via API

```python
import requests

# Configurar provedor OpenAI
response = requests.post(
    "http://localhost:8181/api/providers/openai/config",
    json={
        "api_key": "sk-your-key",
        "model": "gpt-4o",
        "max_tokens": 4000,
        "temperature": 0.7,
        "timeout": 30
    }
)

# Configurar provedor Gemini
response = requests.post(
    "http://localhost:8181/api/providers/gemini/config", 
    json={
        "api_key": "your-google-key",
        "model": "gemini-1.5-pro",
        "max_tokens": 8192,
        "temperature": 0.7
    }
)
```

### Configuração via Arquivo .env

```bash
# .env
# OpenAI Configuration
OPENAI_API_KEY=sk-your-openai-key
OPENAI_MODEL=gpt-4o
OPENAI_MAX_TOKENS=4000
OPENAI_TEMPERATURE=0.7
OPENAI_TIMEOUT=30

# Gemini Configuration  
GOOGLE_API_KEY=your-google-key
GEMINI_MODEL=gemini-1.5-pro
GEMINI_MAX_TOKENS=8192
GEMINI_TEMPERATURE=0.7

# Ollama Configuration
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.1
OLLAMA_MAX_TOKENS=2048
OLLAMA_TEMPERATURE=0.7

# Default Provider
DEFAULT_PROVIDER=openai
```

### Configuração Avançada

```python
# Configuração de múltiplos provedores com failover
provider_config = {
    "providers": {
        "openai": {
            "models": {
                "gpt-4o": {"priority": 1, "max_tokens": 4000},
                "gpt-4o-mini": {"priority": 2, "max_tokens": 8000}
            },
            "fallback": "gemini"
        },
        "gemini": {
            "models": {
                "gemini-1.5-pro": {"priority": 1, "max_tokens": 8192},
                "gemini-1.5-flash": {"priority": 2, "max_tokens": 16384}
            },
            "fallback": "openai"
        },
        "ollama": {
            "models": {
                "llama3.1": {"priority": 1, "max_tokens": 2048},
                "codellama": {"priority": 2, "max_tokens": 2048}
            },
            "fallback": null  # No fallback for local models
        }
    },
    "default": "openai",
    "auto_failover": True
}
```

## 🎯 Estratégias de Uso

### Seleção Inteligente de Modelos

```python
class ModelSelector:
    def __init__(self):
        self.task_model_mapping = {
            "code_generation": {
                "preferred": "openai:gpt-4o",
                "fallback": "gemini:gemini-1.5-pro",
                "economic": "openai:gpt-4o-mini"
            },
            "document_analysis": {
                "preferred": "gemini:gemini-1.5-pro",  # Long context
                "fallback": "openai:gpt-4o",
                "economic": "gemini:gemini-1.5-flash"
            },
            "simple_chat": {
                "preferred": "openai:gpt-4o-mini",
                "fallback": "gemini:gemini-1.5-flash",
                "economic": "ollama:llama3.1"
            },
            "complex_reasoning": {
                "preferred": "openai:gpt-4o",
                "fallback": "gemini:gemini-1.5-pro",
                "economic": "openai:gpt-4-turbo"
            }
        }
    
    async def select_model(self, task_type: str, budget: str = "balanced"):
        """
        Seleciona modelo baseado no tipo de tarefa e orçamento
        """
        mapping = self.task_model_mapping.get(task_type)
        
        if budget == "high":
            return mapping["preferred"]
        elif budget == "low":
            return mapping["economic"]
        else:
            return mapping["preferred"]
```

### Balanceamento de Carga

```python
class LoadBalancer:
    def __init__(self):
        self.providers = {
            "openai": {"current_load": 0, "max_concurrent": 10},
            "gemini": {"current_load": 0, "max_concurrent": 5},
            "ollama": {"current_load": 0, "max_concurrent": 3}
        }
    
    async def get_available_provider(self, preferred_provider: str = None):
        """
        Retorna provedor disponível com menor carga
        """
        if preferred_provider:
            provider = self.providers[preferred_provider]
            if provider["current_load"] < provider["max_concurrent"]:
                return preferred_provider
        
        # Encontra provedor com menor carga
        available = [
            name for name, config in self.providers.items()
            if config["current_load"] < config["max_concurrent"]
        ]
        
        if available:
            return min(available, key=lambda x: self.providers[x]["current_load"])
        
        raise Exception("All providers at maximum capacity")
```

### Estratégias de Prompt

#### Para Geração de Código

```python
async def generate_code_with_ai(
    task_description: str,
    context: str = None,
    language: str = "python"
):
    """
    Gera código usando estratégias otimizadas
    """
    prompt = f"""
    You are an expert {language} developer. Generate clean, production-ready code.
    
    Task: {task_description}
    
    Requirements:
    - Follow PEP 8 standards
    - Include type hints
    - Add error handling
    - Write docstrings
    - Include examples in docstrings
    
    {f'Context: {context}' if context else ''}
    
    Generate only the code, no explanations.
    """
    
    # Usa modelo especializado em código
    model = await model_selector.select_model("code_generation", "balanced")
    
    response = await ai_client.generate(
        prompt=prompt,
        model=model,
        max_tokens=2000,
        temperature=0.3  # Menos aleatoriedade para código
    )
    
    return response
```

#### Para Análise de Documentos

```python
async def analyze_document_with_ai(
    document_content: str,
    analysis_type: str = "summary"
):
    """
    Analisa documentos usando modelos com contexto longo
    """
    prompt = f"""
    Analyze the following document and provide a {analysis_type}.
    
    Document:
    {document_content}
    
    Analysis requirements:
    - Extract key points
    - Identify main themes
    - Summarize important information
    - Maintain objectivity
    
    Format the analysis in clear sections with headings.
    """
    
    # Usa modelo com contexto longo
    model = "gemini:gemini-1.5-pro"  # 2M tokens context
    
    response = await ai_client.generate(
        prompt=prompt,
        model=model,
        max_tokens=4000,
        temperature=0.5
    )
    
    return response
```

#### Para RAG (Retrieval-Augmented Generation)

```python
async def rag_with_ai(
    query: str,
    context_chunks: List[str],
    conversation_history: List[dict] = None
):
    """
    Implementação de RAG com múltiplos modelos
    """
    # Formata contexto
    context = "\n\n".join([
        f"Chunk {i+1}: {chunk}" 
        for i, chunk in enumerate(context_chunks)
    ])
    
    prompt = f"""
    Using the provided context, answer the user's question.
    
    Context:
    {context}
    
    Question: {query}
    
    Instructions:
    - Base your answer ONLY on the provided context
    - If context doesn't contain the answer, say "I don't have enough information"
    - Cite relevant parts of the context
    - Be concise but thorough
    
    Answer:
    """
    
    # Usa modelo econômico para RAG
    model = await model_selector.select_model("rag", "low")
    
    response = await ai_client.generate(
        prompt=prompt,
        model=model,
        max_tokens=1000,
        temperature=0.3
    )
    
    return response
```

## 💰 Otimização de Custos

### Estratégias de Redução de Custos

#### 1. Seleção Econômica de Modelos

```python
class CostOptimizer:
    def __init__(self):
        self.model_costs = {
            "openai:gpt-4o": 0.0050,
            "openai:gpt-4o-mini": 0.00015,
            "openai:gpt-4-turbo": 0.0100,
            "gemini:gemini-1.5-pro": 0.00125,
            "gemini:gemini-1.5-flash": 0.000075,
            "ollama:llama3.1": 0.0  # Local = free
        }
    
    async def optimize_model_selection(
        self, 
        task_type: str, 
        complexity: str = "medium",
        budget_limit: float = None
    ):
        """
        Seleciona modelo mais econômico que atende requisitos
        """
        candidates = []
        
        # Modelos candidatos por tipo de tarefa
        if task_type == "code_generation":
            candidates = [
                "openai:gpt-4o-mini",
                "gemini:gemini-1.5-flash", 
                "ollama:codellama"
            ]
        elif task_type == "document_analysis":
            candidates = [
                "gemini:gemini-1.5-flash",
                "openai:gpt-4o-mini"
            ]
        
        # Filtra por orçamento
        if budget_limit:
            candidates = [
                model for model in candidates
                if self.model_costs[model] * 10 <= budget_limit  # Estimativa 10K tokens
            ]
        
        # Retorna mais econômico
        return min(candidates, key=lambda x: self.model_costs[x])
```

#### 2. Cache de Respostas

```python
class ResponseCache:
    def __init__(self):
        self.cache = {}
        self.ttl = 3600  # 1 hora
    
    async def get_cached_response(
        self, 
        prompt: str, 
        model: str,
        temperature: float
    ):
        """
        Retorna resposta cacheada se existir
        """
        cache_key = hashlib.md5(
            f"{prompt}:{model}:{temperature}".encode()
        ).hexdigest()
        
        cached = self.cache.get(cache_key)
        if cached and time.time() - cached["timestamp"] < self.ttl:
            return cached["response"]
        
        return None
    
    async def cache_response(
        self, 
        prompt: str, 
        model: str,
        temperature: float,
        response: str
    ):
        """
        Armazena resposta no cache
        """
        cache_key = hashlib.md5(
            f"{prompt}:{model}:{temperature}".encode()
        ).hexdigest()
        
        self.cache[cache_key] = {
            "response": response,
            "timestamp": time.time()
        }
```

#### 3. Compressão de Contexto

```python
async def compress_context(
    context_chunks: List[str],
    max_tokens: int = 4000
):
    """
    Comprime contexto para reduzir custos
    """
    if len(context_chunks) <= 3:
        return context_chunks
    
    # Usa IA para resumir contexto
    summary_prompt = f"""
    Summarize the following text chunks concisely, preserving key information:
    
    {' '.join(context_chunks)}
    
    Summary:
    """
    
    summary = await ai_client.generate(
        prompt=summary_prompt,
        model="openai:gpt-4o-mini",  # Modelo econômico
        max_tokens=1000
    )
    
    return [summary]
```

### Monitoramento de Custos

```python
class CostMonitor:
    def __init__(self):
        self.usage = {
            "daily": {},
            "monthly": {},
            "by_model": {},
            "by_task": {}
        }
    
    async def track_usage(
        self, 
        model: str, 
        tokens_used: int, 
        task_type: str
    ):
        """
        Registra uso para monitoramento de custos
        """
        cost = self.calculate_cost(model, tokens_used)
        
        # Registro diário
        today = datetime.now().strftime("%Y-%m-%d")
        self.usage["daily"][today] = self.usage["daily"].get(today, 0) + cost
        
        # Registro por modelo
        self.usage["by_model"][model] = self.usage["by_model"].get(model, 0) + cost
        
        # Registro por tipo de tarefa
        self.usage["by_task"][task_type] = self.usage["by_task"].get(task_type, 0) + cost
    
    def calculate_cost(self, model: str, tokens: int):
        """
        Calcula custo baseado no modelo e tokens
        """
        cost_per_1k = {
            "openai:gpt-4o": 0.0050,
            "openai:gpt-4o-mini": 0.00015,
            "gemini:gemini-1.5-pro": 0.00125,
            "gemini:gemini-1.5-flash": 0.000075
        }
        
        return (tokens / 1000) * cost_per_1k.get(model, 0)
    
    def get_cost_report(self, period: str = "daily"):
        """
        Gera relatório de custos
        """
        return {
            "period": period,
            "total_cost": sum(self.usage[period].values()),
            "by_model": self.usage["by_model"],
            "by_task": self.usage["by_task"],
            "top_costly_tasks": sorted(
                self.usage["by_task"].items(),
                key=lambda x: x[1],
                reverse=True
            )[:5]
        }
```

## 📊 Monitoramento de Performance

### Métricas Chave

```python
class PerformanceMonitor:
    def __init__(self):
        self.metrics = {
            "response_times": [],
            "error_rates": {},
            "token_usage": {},
            "model_performance": {}
        }
    
    async def track_request(
        self, 
        model: str, 
        response_time: float, 
        tokens: int,
        success: bool
    ):
        """
        Registra métricas de performance
        """
        # Tempo de resposta
        self.metrics["response_times"].append({
            "model": model,
            "time": response_time,
            "timestamp": time.time()
        })
        
        # Taxa de erros
        if not success:
            self.metrics["error_rates"][model] = self.metrics["error_rates"].get(model, 0) + 1
        
        # Uso de tokens
        self.metrics["token_usage"][model] = self.metrics["token_usage"].get(model, 0) + tokens
        
        # Performance por modelo
        if model not in self.metrics["model_performance"]:
            self.metrics["model_performance"][model] = []
        
        self.metrics["model_performance"][model].append({
            "response_time": response_time,
            "tokens": tokens,
            "tokens_per_second": tokens / response_time if response_time > 0 else 0
        })
    
    def get_performance_report(self):
        """
        Gera relatório de performance
        """
        return {
            "average_response_times": {
                model: np.mean([m["time"] for m in metrics if m["model"] == model])
                for model in set(m["model"] for m in self.metrics["response_times"])
            },
            "error_rates": {
                model: count / sum(m["model"] == model for m in self.metrics["response_times"])
                for model, count in self.metrics["error_rates"].items()
            },
            "total_tokens": {
                model: total
                for model, total in self.metrics["token_usage"].items()
            },
            "throughput": {
                model: np.mean([m["tokens_per_second"] for m in metrics])
                for model, metrics in self.metrics["model_performance"].items()
            }
        }
```

### Alertas de Performance

```python
class PerformanceAlerts:
    def __init__(self):
        self.thresholds = {
            "response_time": 30.0,  # segundos
            "error_rate": 0.05,     # 5%
            "tokens_per_second": 10.0  # tokens/segundo mínimo
        }
    
    async def check_performance(self, metrics: dict):
        """
        Verifica métricas e gera alertas
        """
        alerts = []
        
        # Verifica tempos de resposta
        for model, avg_time in metrics["average_response_times"].items():
            if avg_time > self.thresholds["response_time"]:
                alerts.append({
                    "type": "slow_response",
                    "model": model,
                    "value": avg_time,
                    "threshold": self.thresholds["response_time"]
                })
        
        # Verifica taxas de erro
        for model, error_rate in metrics["error_rates"].items():
            if error_rate > self.thresholds["error_rate"]:
                alerts.append({
                    "type": "high_error_rate",
                    "model": model,
                    "value": error_rate,
                    "threshold": self.thresholds["error_rate"]
                })
        
        # Verifica throughput
        for model, throughput in metrics["throughput"].items():
            if throughput < self.thresholds["tokens_per_second"]:
                alerts.append({
                    "type": "low_throughput",
                    "model": model,
                    "value": throughput,
                    "threshold": self.thresholds["tokens_per_second"]
                })
        
        return alerts
```

## 🛠️ Solução de Problemas

### Problemas Comuns

#### 1. Erros de API Key

```python
# Verificar configuração de API keys
async def verify_api_keys():
    """
    Verifica se todas as API keys estão configuradas corretamente
    """
    providers = ["openai", "gemini"]
    results = {}
    
    for provider in providers:
        try:
            # Testa conexão simples
            await ai_client.test_connection(provider)
            results[provider] = {"status": "ok", "message": "Connected"}
        except Exception as e:
            results[provider] = {"status": "error", "message": str(e)}
    
    return results
```

#### 2. Timeouts e Latência

```python
# Configuração de timeouts adaptativos
class AdaptiveTimeout:
    def __init__(self):
        self.base_timeout = 30
        self.max_timeout = 120
        self.failure_counts = {}
    
    def get_timeout(self, provider: str):
        """
        Retorna timeout adaptativo baseado em falhas anteriores
        """
        failures = self.failure_counts.get(provider, 0)
        
        # Aumenta timeout exponencialmente
        timeout = min(
            self.base_timeout * (2 ** failures),
            self.max_timeout
        )
        
        return timeout
    
    def record_success(self, provider: str):
        """
        Reseta contador de falhas em sucesso
        """
        self.failure_counts[provider] = 0
    
    def record_failure(self, provider: str):
        """
        Incrementa contador de falhas
        """
        self.failure_counts[provider] = self.failure_counts.get(provider, 0) + 1
```

#### 3. Rate Limiting

```python
# Gerenciamento de rate limiting
class RateLimiter:
    def __init__(self):
        self.requests = {}
        self.limits = {
            "openai": {"requests_per_minute": 60, "tokens_per_minute": 90000},
            "gemini": {"requests_per_minute": 60, "tokens_per_minute": 32000}
        }
    
    async def can_make_request(self, provider: str, tokens: int = 0):
        """
        Verifica se requisição pode ser feita sem exceder limites
        """
        now = time.time()
        minute_key = int(now // 60)
        
        if provider not in self.requests:
            self.requests[provider] = {}
        
        if minute_key not in self.requests[provider]:
            self.requests[provider][minute_key] = {
                "requests": 0,
                "tokens": 0
            }
        
        current = self.requests[provider][minute_key]
        limit = self.limits[provider]
        
        return (
            current["requests"] < limit["requests_per_minute"] and
            current["tokens"] + tokens <= limit["tokens_per_minute"]
        )
    
    async def record_request(self, provider: str, tokens: int = 0):
        """
        Registra requisição para rate limiting
        """
        now = time.time()
        minute_key = int(now // 60)
        
        self.requests[provider][minute_key]["requests"] += 1
        self.requests[provider][minute_key]["tokens"] += tokens
        
        # Limpa dados antigos
        old_keys = [
            k for k in self.requests[provider].keys()
            if k < minute_key - 10
        ]
        for key in old_keys:
            del self.requests[provider][key]
```

### Debug de Integração

```python
# Ferramentas de debug
class IntegrationDebugger:
    async def debug_request(
        self, 
        prompt: str, 
        model: str, 
        provider: str
    ):
        """
        Debug completo de requisição AI
        """
        debug_info = {
            "timestamp": time.time(),
            "prompt_length": len(prompt),
            "prompt_preview": prompt[:200] + "...",
            "model": model,
            "provider": provider,
            "environment": os.environ.get("ENV", "development")
        }
        
        try:
            # Testa conexão
            connection_test = await ai_client.test_connection(provider)
            debug_info["connection_test"] = connection_test
            
            # Teste de requisição real
            start_time = time.time()
            response = await ai_client.generate(
                prompt=prompt,
                model=model,
                max_tokens=100  # Pequeno para debug
            )
            end_time = time.time()
            
            debug_info.update({
                "success": True,
                "response_time": end_time - start_time,
                "response_length": len(response),
                "response_preview": response[:200] + "..."
            })
            
        except Exception as e:
            debug_info.update({
                "success": False,
                "error": str(e),
                "error_type": type(e).__name__,
                "traceback": traceback.format_exc()
            })
        
        return debug_info
```

## 🎯 Melhores Práticas

### Para Configuração

1. **Use múltiplos provedores**: Configure pelo menos 2 provedores para redundância
2. **Configure timeouts apropriados**: Ajuste baseado na complexidade da tarefa
3. **Monitore uso**: Acompanhe custos e performance regularmente
4. **Teste fallbacks**: Verifique se failover funciona corretamente

### Para Otimização de Custos

1. **Selecione modelos apropriados**: Use modelos econômicos para tarefas simples
2. **Implemente cache**: Cache respostas para perguntas comuns
3. **Comprima contexto**: Resuma contexto grande quando possível
4. **Monitore orçamentos**: Configure alertas para excessos de custo

### Para Performance

1. **Use balanceamento de carga**: Distribua requisições entre provedores
2. **Implemente retry inteligente**: Retry com backoff exponencial
3. **Monitore latência**: Acompanhe tempos de resposta
4. **Otimize prompts**: Prompts mais claros = respostas melhores e mais rápidas

### Exemplo de Configuração Completa

```yaml
# Configuração ideal de integração AI
ai_integration:
  providers:
    openai:
      api_key: "${OPENAI_API_KEY}"
      models:
        gpt-4o:
          priority: 1
          max_tokens: 4000
          temperature: 0.7
          uses: ["code_generation", "complex_analysis"]
        gpt-4o-mini:
          priority: 2
          max_tokens: 8000
          temperature: 0.7
          uses: ["simple_tasks", "rag"]
    
    gemini:
      api_key: "${GOOGLE_API_KEY}"
      models:
        gemini-1.5-pro:
          priority: 1
          max_tokens: 8192
          temperature: 0.7
          uses: ["document_analysis", "long_context"]
        gemini-1.5-flash:
          priority: 2
          max_tokens: 16384
          temperature: 0.7
          uses: ["fast_tasks", "bulk_processing"]
    
    ollama:
      base_url: "http://localhost:11434"
      models:
        llama3.1:
          priority: 1
          max_tokens: 2048
          temperature: 0.7
          uses: ["local_processing", "privacy_sensitive"]
  
  optimization:
    caching: true
    cache_ttl: 3600
    cost_monitoring: true
    auto_failover: true
    
  monitoring:
    track_costs: true
    track_performance: true
    alert_thresholds:
      response_time: 30
      error_rate: 0.05
      daily_budget: 10.0
  
  security:
    encrypt_keys: true
    mask_logs: true
    audit_usage: true
```

Esta documentação cobre a integração do Archon com modelos AI. Para informações específicas sobre implementação ou API, consulte as seções relevantes da documentação.