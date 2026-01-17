# Projetos Azure IA - DIO Bootcamp

Este repositório contém dois projetos desenvolvidos no Google Colab utilizando serviços de IA e tradução do Azure.

## 📋 Projetos

### 1. **Document Translator (Untitled0.ipynb)**

Traduz documentos Word (.docx) para português usando a API Azure Translator.

#### 🎯 Funcionalidades
- Extração de texto de arquivos Word
- Tradução de conteúdo utilizando Azure Cognitive Services
- Geração de documento traduzido em novo arquivo .docx

#### 🔧 Tecnologias
- `requests`: Requisições HTTP
- `python-docx`: Manipulação de documentos Word
- **Azure Translator API**: Serviço de tradução na nuvem

#### 📝 Como Usar
```python
from docx import Document

# Configurar credenciais
subscription_key = "sua_chave_aqui"
endpoint = "https://api.cognitive.microsofttranslator.com"
location = "eastus2"

# Traduzir documento
translated_file = translate_document("documento.docx")
```

#### ⚙️ Variáveis de Ambiente
- `subscription_key`: Chave de acesso Azure Translator
- `endpoint`: URL do serviço Azure Translator
- `location`: Região do Azure (ex: eastus2)

---

### 2. **Article Translator with LLM (Untitled1.ipynb)**

Extrai artigos de URLs e traduz utilizando Azure OpenAI com modelos de linguagem avançados.

#### 🎯 Funcionalidades
- Extração de texto de artigos web (remove scripts, estilos e HTML)
- Tradução inteligente utilizando Azure OpenAI
- Suporte a múltiplos idiomas
- Resposta formatada em Markdown

#### 🔧 Tecnologias
- `requests`: Requisições HTTP
- `BeautifulSoup4`: Web scraping e parsing HTML
- `LangChain`: Integração com Azure OpenAI
- **Azure OpenAI**: Modelos GPT para tradução inteligente

#### 📝 Como Usar
```python
# Configurar cliente Azure OpenAI
client = AzureChatOpenAI(
    azure_endpoint="seu_endpoint",
    api_key="sua_chave",
    api_version="2024-12-01-preview",
    deployment_name="seu_modelo"
)

# Extrair e traduzir artigo
url = 'https://dev.to/kenakamu/azure-open-ai-in-vnet-3alo'
text = extract_text_from_url(url)
translated = translate_article(text, "pt-br")
```

#### ⚙️ Variáveis de Ambiente
- `azure_endpoint`: URL do Azure OpenAI
- `api_key`: Chave de acesso Azure OpenAI
- `api_version`: Versão da API (ex: 2024-12-01-preview)
- `deployment_name`: Nome do modelo implantado

---

## 🚀 Instalação

### Dependências

```bash
pip install requests beautifulsoup4 openai langchain-openai python-docx
```

### Configuração no Google Colab

1. Clone o repositório ou copie os notebooks para seu Colab
2. Configure as credenciais do Azure nos notebooks
3. Execute as células na ordem indicada

---

## 🔐 Segurança

⚠️ **Importante**: Nunca compartilhe suas chaves de API publicamente. Utilize variáveis de ambiente ou Google Colab Secrets.

```python
# Usar Google Colab Secrets (seguro)
from google.colab import userdata
api_key = userdata.get('AZURE_API_KEY')
```

---

## 📚 Recursos

- [Azure Translator Documentation](https://learn.microsoft.com/en-us/azure/cognitive-services/translator/)
- [Azure OpenAI Documentation](https://learn.microsoft.com/en-us/azure/cognitive-services/openai/)
- [LangChain Documentation](https://python.langchain.com/)

---

## 👩‍💻 Autor

Desenvolvido como parte do **DIO Bootcamp - Microsoft Certification Challenge - AI 102**

---

## 📄 Licença

Este projeto está disponível para fins educacionais.
