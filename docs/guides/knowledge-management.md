# 🎯 Gestão de Conhecimento

Este guia cobre as funcionalidades avançadas de gestão de conhecimento do Archon, incluindo web crawling, processamento de documentos e estratégias de busca.

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Web Crawling Inteligente](#web-crawling-inteligente)
- [Processamento de Documentos](#processamento-de-documentos)
- [Busca Vetorial e RAG](#busca-vetorial-e-rag)
- [Extração de Código](#extração-de-código)
- [Organização de Fontes](#organização-de-fontes)
- [Melhores Práticas](#melhores-práticas)

## 🌐 Visão Geral

O sistema de gestão de conhecimento do Archon transforma documentação desestruturada em conhecimento pesquisável e acionável:

```
Fontes Externas → Processamento → Indexação → Busca Inteligente
     ↓                    ↓           ↓           ↓
Sites, PDFs, Docs → Chunking → Embeddings → RAG + Contexto
```

### Componentes Principais

- **Crawler Inteligente**: Detecta e navega estruturas de sites automaticamente
- **Processador de Documentos**: Lida com PDFs, Word, Markdown e texto
- **Busca Semântica**: Usa embeddings para busca contextual
- **Extração de Código**: Identifica e indexa exemplos de código
- **Gestão de Fontes**: Organiza conhecimento por origem e tipo

## 🕷️ Web Crawling Inteligente

### Estratégias de Crawling

O Archon implementa múltiplas estratégias para extrair conteúdo de sites:

```python
# Detecção automática de estrutura
async def detect_site_structure(url: str) -> SiteStructure:
    """
    Analisa a estrutura do site para determinar a melhor estratégia de crawling
    """
    # Detecta sitemap.xml
    # Analisa estrutura de navegação
    # Identifica padrões de URL
    # Determina profundidade ótima
```

### Configuração de Crawling

```yaml
# Configuração avançada de crawling
crawling:
  strategy: "intelligent"  # intelligent, sitemap, depth, breadth
  max_depth: 5
  max_pages: 1000
  delay: 1.0  # segundos entre requisições
  respect_robots_txt: true
  user_agent: "Archon-Crawler/1.0"
  
  # Filtros de conteúdo
  include_patterns:
    - "*/docs/*"
    - "*/documentation/*"
    - "*.md"
    - "*.txt"
  
  exclude_patterns:
    - "*/api/*"
    - "*/admin/*"
    - "*/login/*"
    - "*test*"
```

### Exemplos de Crawling

#### Crawling de Documentação Técnica

```bash
# Via interface web
1. Knowledge Base → Crawl Website
2. URL: https://docs.python.org/3/
3. Strategy: Intelligent (default)
4. Max Pages: 500
5. Start Crawling
```

#### Crawling via API

```python
import requests

# Iniciar crawling programático
response = requests.post('http://localhost:8181/api/crawl', json={
    'url': 'https://fastapi.tiangolo.com/',
    'strategy': 'intelligent',
    'max_pages': 200,
    'include_patterns': ['*/tutorial/*', '*/advanced/*'],
    'exclude_patterns': ['*/api-reference/*']
})

crawl_id = response.json()['crawl_id']
```

### Monitoramento de Progresso

```typescript
// Monitorar crawling em tempo real
const { data: crawlProgress } = useCrawlProgressPolling(crawlId);

// Progresso inclui:
// - páginas processadas
// - páginas encontradas
// - erros por página
// - status atual
// - tempo estimado restante
```

## 📄 Processamento de Documentos

### Formatos Suportados

| Formato | Descrição | Recursos Especiais |
|---------|------------|-------------------|
| **PDF** | Documentos PDF | Extração de texto, metadados |
| **Word** | Documentos .docx | Preservação de formatação |
| **Markdown** | Arquivos .md | Sintaxe highlighting |
| **Texto** | Arquivos .txt | Processamento direto |
| **HTML** | Páginas web | Limpeza de HTML |

### Estratégias de Chunking

O Archon usa estratégias inteligentes para dividir documentos em pedaços pesquisáveis:

```python
class DocumentChunker:
    def __init__(self, strategy: str = "semantic"):
        self.strategy = strategy
    
    async def chunk_document(self, document: Document) -> List[Chunk]:
        """
        Divide documento em chunks baseado na estratégia selecionada
        """
        if self.strategy == "semantic":
            return await self.semantic_chunking(document)
        elif self.strategy == "fixed":
            return await self.fixed_size_chunking(document)
        elif self.strategy == "paragraph":
            return await self.paragraph_chunking(document)
```

#### Chunking Semântico

```python
async def semantic_chunking(self, document: Document) -> List[Chunk]:
    """
    Divide documento baseado em significado semântico
    - Mantém coerência temática
    - Respeita limites de tokens
    - Preserva contexto
    """
    chunks = []
    current_chunk = []
    current_tokens = 0
    
    for paragraph in document.paragraphs:
        paragraph_tokens = count_tokens(paragraph)
        
        # Se adicionar este parágrafo excede o limite
        if current_tokens + paragraph_tokens > MAX_CHUNK_TOKENS:
            # Salva chunk atual
            if current_chunk:
                chunks.append(self.create_chunk(current_chunk))
            current_chunk = [paragraph]
            current_tokens = paragraph_tokens
        else:
            current_chunk.append(paragraph)
            current_tokens += paragraph_tokens
    
    # Adiciona último chunk
    if current_chunk:
        chunks.append(self.create_chunk(current_chunk))
    
    return chunks
```

### Upload de Documentos

#### Via Interface Web

```bash
# Upload simples
1. Knowledge Base → Upload Document
2. Selecione arquivo(s)
3. Configure opções (opcional)
4. Upload

# Upload em lote
1. Knowledge Base → Batch Upload
2. Selecione múltiplos arquivos
3. Configure processamento
4. Iniciar upload
```

#### Via API

```python
import requests

# Upload de documento único
with open('document.pdf', 'rb') as f:
    response = requests.post(
        'http://localhost:8181/api/documents/upload',
        files={'file': f},
        data={
            'chunking_strategy': 'semantic',
            'metadata': '{"category": "technical", "version": "1.0"}'
        }
    )

document_id = response.json()['document_id']
```

## 🔍 Busca Vetorial e RAG

### Arquitetura RAG

O Archon implementa Retrieval-Augmented Generation (RAG) avançado:

```
Query → Embedding → Busca Vetorial → Re-rank → Contexto → LLM → Resposta
   ↓        ↓           ↓            ↓         ↓       ↓       ↓
Texto   Vetor     Similaridade  Relevância  Top-K   Prompt  Resposta
```

### Estratégias de Busca

#### Busca Híbrida

```python
async def hybrid_search(
    query: str,
    sources: List[str] = None,
    match_count: int = 5
) -> SearchResults:
    """
    Combina busca semântica e keyword para melhores resultados
    """
    # Busca vetorial (semântica)
    semantic_results = await vector_search(query, sources)
    
    # Busca keyword (BM25)
    keyword_results = await keyword_search(query, sources)
    
    # Combina e re-rankea resultados
    combined_results = combine_and_rerank(
        semantic_results,
        keyword_results,
        weights={'semantic': 0.7, 'keyword': 0.3}
    )
    
    return combined_results[:match_count]
```

#### Contextual Embeddings

```python
async def create_contextual_embeddings(
    chunks: List[Chunk],
    document_context: Document
) -> List[Embedding]:
    """
    Cria embeddings que incluem contexto do documento
    """
    embeddings = []
    
    for i, chunk in enumerate(chunks):
        # Adiciona contexto do documento
        context_prompt = f"""
        Document: {document.title}
        Section: {chunk.section}
        Content: {chunk.text}
        
        This chunk is part of: {document.description}
        """
        
        embedding = await embedding_model.encode(context_prompt)
        embeddings.append(embedding)
    
    return embeddings
```

### Re-ranking Avançado

```python
class ResultReranker:
    def __init__(self):
        self.cross_encoder = CrossEncoderModel()
    
    async def rerank_results(
        self,
        query: str,
        results: List[SearchResult]
    ) -> List[SearchResult]:
        """
        Re-rankea resultados usando cross-encoder
        """
        # Calcula relevância para cada par query-documento
        scores = await self.cross_encoder.predict(
            [(query, result.content) for result in results]
        )
        
        # Reordena resultados por score
        sorted_results = sorted(
            zip(results, scores),
            key=lambda x: x[1],
            reverse=True
        )
        
        return [result for result, _ in sorted_results]
```

## 💻 Extração de Código

### Detecção de Código

O Archon automaticamente detecta e extrai exemplos de código da documentação:

```python
class CodeExtractor:
    def __init__(self):
        self.language_patterns = {
            'python': r'```python\n(.*?)\n```',
            'javascript': r'```javascript\n(.*?)\n```',
            'typescript': r'```typescript\n(.*?)\n```',
            'bash': r'```bash\n(.*?)\n```',
            'sql': r'```sql\n(.*?)\n```',
        }
    
    async def extract_code_examples(
        self,
        document: Document
    ) -> List[CodeExample]:
        """
        Extrai exemplos de código com contexto
        """
        examples = []
        
        for language, pattern in self.language_patterns.items():
            matches = re.findall(pattern, document.content, re.DOTALL)
            
            for match in matches:
                example = CodeExample(
                    language=language,
                    code=match.strip(),
                    context=self.get_context(match, document),
                    relevance_score=self.calculate_relevance(match)
                )
                examples.append(example)
        
        return examples
```

### Análise de Código

```python
async def analyze_code_example(
    example: CodeExample
) -> CodeAnalysis:
    """
    Analisa exemplo de código para extrair metadados
    """
    analysis = CodeAnalysis(
        functions=extract_functions(example.code),
        classes=extract_classes(example.code),
        imports=extract_imports(example.code),
        complexity=calculate_complexity(example.code),
        dependencies=identify_dependencies(example.code)
    )
    
    return analysis
```

### Busca de Código Especializada

```python
async def search_code_examples(
    query: str,
    language: str = None,
    sources: List[str] = None,
    match_count: int = 5
) -> List[CodeExample]:
    """
    Busca exemplos de código com filtros avançados
    """
    # Constrói query de busca
    search_query = f"{query}"
    if language:
        search_query += f" language:{language}"
    
    # Busca usando embeddings especializados para código
    results = await code_vector_search(search_query, sources)
    
    # Filtra e rankea por relevância
    filtered_results = [
        result for result in results
        if self.matches_criteria(result, query, language)
    ]
    
    return filtered_results[:match_count]
```

## 📁 Organização de Fontes

### Gestão de Fontes

```python
class SourceManager:
    def __init__(self):
        self.sources: Dict[str, Source] = {}
    
    async def create_source(
        self,
        url: str,
        source_type: SourceType,
        config: SourceConfig
    ) -> Source:
        """
        Cria nova fonte de conhecimento
        """
        source = Source(
            id=generate_id(),
            url=url,
            type=source_type,
            config=config,
            status=SourceStatus.PENDING,
            created_at=datetime.now()
        )
        
        self.sources[source.id] = source
        return source
    
    async def update_source_status(
        self,
        source_id: str,
        status: SourceStatus,
        metadata: Dict = None
    ):
        """
        Atualiza status da fonte
        """
        if source_id in self.sources:
            self.sources[source_id].status = status
            self.sources[source_id].updated_at = datetime.now()
            if metadata:
                self.sources[source_id].metadata.update(metadata)
```

### Categorização Automática

```python
async def categorize_source(
    source: Source,
    content: str
) -> List[str]:
    """
    Categoriza fonte automaticamente baseado no conteúdo
    """
    # Extrai características do conteúdo
    features = await self.extract_features(content)
    
    # Classifica usando modelo ML
    categories = await self.category_classifier.predict(features)
    
    # Adiciona tags baseado em padrões
    tags = await self.generate_tags(content)
    
    return categories + tags
```

### Versão de Documentos

```python
class DocumentVersioning:
    def __init__(self):
        self.versions: Dict[str, List[DocumentVersion]] = {}
    
    async def create_version(
        self,
        document_id: str,
        content: str,
        changes: str
    ) -> DocumentVersion:
        """
        Cria nova versão do documento
        """
        version = DocumentVersion(
            document_id=document_id,
            version_number=len(self.versions.get(document_id, [])) + 1,
            content=content,
            changes=changes,
            created_at=datetime.now()
        )
        
        if document_id not in self.versions:
            self.versions[document_id] = []
        
        self.versions[document_id].append(version)
        return version
```

## 🎯 Melhores Práticas

### Para Web Crawling

1. **Respeite robots.txt**: Sempre verifique e respeite as regras do site
2. **Limite de taxa**: Use delays apropriados para não sobrecarregar servidores
3. **Seja específico**: Foque em páginas relevantes em vez de crawling geral
4. **Monitore erros**: Acompanhe páginas falhas e retry estratégico

### Para Processamento de Documentos

1. **Escolha a estratégia certa**: Use chunking semântico para documentos técnicos
2. **Preserve contexto**: Mantenha informações importantes nos chunks
3. **Valide qualidade**: Verifique se chunks fazem sentido isoladamente
4. **Metadados importantes**: Inclua categoria, versão, e tags

### Para Busca e RAG

1. **Combine estratégias**: Use busca híbrida para melhores resultados
2. **Re-ranquee resultados**: Aplique re-ranking para melhor relevância
3. **Limite contexto: Use contexto relevante (top-K) para LLMs
4. **Monitore performance**: Acompanhe latência e relevância

### Para Gestão de Fontes

1. **Organize por projeto**: Agrupe fontes relacionadas
2. **Versione documentos**: Mantenha histórico de mudanças
3. **Monitore saúde**: Verifique status das fontes regularmente
4. **Limpeza periódica**: Remova fontes obsoletas ou irrelevantes

### Exemplo de Configuração Completa

```yaml
# Configuração avançada de gestão de conhecimento
knowledge_management:
  crawling:
    default_strategy: "intelligent"
    max_pages_per_source: 1000
    concurrent_crawls: 3
    retry_attempts: 3
    timeout: 30
    
  processing:
    chunking:
      strategy: "semantic"
      max_tokens: 1000
      overlap_tokens: 100
      
    extraction:
      extract_code: true
      extract_tables: true
      extract_images: false
      
  search:
    default_match_count: 5
    max_match_count: 20
    reranking: true
    include_metadata: true
    
  storage:
    compression: true
    backup_enabled: true
    retention_days: 365
```

## 📈 Monitoramento e Métricas

### Métricas Chave

- **Coverage**: Percentual de fontes processadas com sucesso
- **Freshness**: Idade média do conteúdo na base de conhecimento
- **Relevance**: Score médio de relevância dos resultados de busca
- **Latency**: Tempo médio de resposta para consultas
- **Error Rate**: Taxa de erros no processamento

### Alertas

```python
class KnowledgeAlerts:
    def __init__(self):
        self.alerts = []
    
    async def check_source_health(self):
        """
        Verifica saúde das fontes e gera alertas
        """
        for source in self.sources.values():
            if source.status == SourceStatus.ERROR:
                await self.create_alert(
                    f"Source {source.id} has been in ERROR state for 24h",
                    severity="high"
                )
            
            if source.last_updated < datetime.now() - timedelta(days=7):
                await self.create_alert(
                    f"Source {source.id} hasn't been updated in 7 days",
                    severity="medium"
                )
```

Esta documentação cobre as funcionalidades avançadas de gestão de conhecimento do Archon. Para informações específicas sobre API ou implementação, consulte as seções relevantes da documentação.