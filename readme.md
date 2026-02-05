# Chat de Regras de Futebol ⚽

Sistema de perguntas e respostas sobre as regras oficiais do futebol utilizando RAG (Retrieval-Augmented Generation) com LangChain e OpenAI.

## 📋 Descrição

Este projeto implementa um chatbot inteligente capaz de responder perguntas sobre as regras oficiais do futebol. Utiliza técnicas de RAG para buscar informações relevantes em um documento PDF e gerar respostas contextualizadas usando modelos de linguagem da OpenAI.

## 🚀 Funcionalidades

- **Carregamento de PDF**: Extrai e processa as regras oficiais do futebol
- **Chunking Inteligente**: Divide o documento em fragmentos menores para melhor indexação
- **Embeddings Vetoriais**: Converte texto em vetores usando OpenAI Embeddings
- **Banco Vetorial**: Armazena e consulta documentos usando ChromaDB
- **RAG Chain**: Recupera contexto relevante e gera respostas precisas
- **Rastreamento de Fontes**: Retorna os trechos específicos utilizados para gerar cada resposta

## 🛠️ Tecnologias

- **Python 3.11**
- **LangChain**: Framework para aplicações com LLMs
- **OpenAI GPT-4o-mini**: Modelo de linguagem para geração de respostas
- **OpenAI Embeddings**: text-embedding-3-small para vetorização
- **ChromaDB**: Banco de dados vetorial
- **PyPDF**: Extração de texto de arquivos PDF
- **Jupyter Notebook**: Ambiente de desenvolvimento interativo

## 📦 Instalação

### Pré-requisitos

- Python 3.11 ou superior
- pip (gerenciador de pacotes Python)
- Chave de API da OpenAI

### Passos

1. **Clone o repositório**:

2. **Crie e ative o ambiente virtual**:
```powershell
python -m venv venv-langchain
.\venv-langchain\Scripts\Activate.ps1
```

3. **Instale as dependências**:
```bash
pip install -r requirements.txt
```

4. **Configure a chave da API OpenAI**:
   - Substitua as chaves de API no notebook pelos seus valores
   - Recomendado: Use variáveis de ambiente com `python-dotenv`

## 📖 Como Usar

### Executando o Notebook

1. Abra o notebook no Jupyter ou VS Code:
```bash
jupyter notebook chat-futebol.ipynb
```

2. Execute as células sequencialmente:
   - **Célula 1**: Importa as bibliotecas necessárias
   - **Célula 2**: Carrega o PDF com as regras do futebol
   - **Célula 3**: Divide o documento em chunks
   - **Célula 4**: Cria embeddings e o banco vetorial ChromaDB
   - **Célula 5**: Configura o retriever, LLM e a chain RAG
   - **Célula 6**: Executa perguntas de teste

### Exemplo de Uso

```python
# Fazer uma pergunta
pergunta = "Um jogador pode usar a mão para marcar um gol?"
response = qa_chain.invoke(pergunta)
print(response.content)

# Obter resposta com fontes
response = rag_with_sources("Qual é a regra do impedimento?")
print("Resposta:", response["result"])
print("Documentos fonte:", response["source_documents"])
```

## 🔧 Configuração

### Parâmetros Principais

- **chunk_size**: 500 caracteres por fragmento
- **chunk_overlap**: 100 caracteres de sobreposição
- **modelo LLM**: gpt-4o-mini
- **modelo embeddings**: text-embedding-3-small
- **retriever k**: 3 documentos mais relevantes

### Estrutura do Banco Vetorial

O banco vetorial ChromaDB é persistido no diretório `./chroma_regras_futebol/` e contém:
- Embeddings dos chunks do documento
- Metadados (fonte, página, etc.)
- Índice de similaridade para busca eficiente

## 📁 Estrutura do Projeto

```
chat-regras-futebol/
├── chat-futebol.ipynb          # Notebook principal
├── readme.md                    # Este arquivo
├── requirements.txt             # Dependências do projeto
├── regras_futebol.pdf          # PDF com as regras (adicionar)
├── chroma_regras_futebol/      # Banco vetorial persistido
└── venv-langchain/             # Ambiente virtual Python
```

## ⚠️ Segurança

**IMPORTANTE**: As chaves de API da OpenAI estão expostas no código.  

**Para uso em produção:**

1. **Use variáveis de ambiente**:
```python
from dotenv import load_dotenv
load_dotenv()

openai_api_key = os.getenv("OPENAI_API_KEY")
```

2. **Crie um arquivo `.env`**:
```
OPENAI_API_KEY=sua-chave-aqui
```

3. **Adicione `.env` ao `.gitignore`**:
```
.env
*.env
```

## 📝 Dependências Principais

```
langchain==1.2.8
langchain-community==0.4.1
langchain-openai
langchain-text-splitters==1.1.0
chromadb
pypdf==6.6.2
python-dotenv==1.2.1
jupyter
ipykernel
```

## 🤝 Contribuindo

Contribuições são bem-vindas! Para contribuir:

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto é parte do curso da Alura sobre LangChain e RAG.

## 🎓 Créditos

Desenvolvido como parte do curso de Inteligência Artificial da Alura.

---

**Nota**: Certifique-se de adicionar o arquivo `regras_futebol.pdf` ao diretório do projeto antes de executar o notebook.
