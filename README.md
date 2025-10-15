# DIO - AI-102 - Projeto 1: Tradução de Artigos

Este projeto faz parte do curso **AI-102 (Microsoft Azure AI Engineer)** da **Digital Innovation One (DIO)**.  
O objetivo é **extrair o conteúdo de um artigo da web e traduzi-lo automaticamente** para outro idioma utilizando a **API do Azure OpenAI** com a biblioteca **LangChain**.

---

## 🚀 Visão Geral

O notebook demonstra um pipeline simples e funcional de **extração e tradução automática de artigos**, com as seguintes etapas principais:

1. **Extração do texto** de um artigo a partir de uma URL, utilizando `requests` e `BeautifulSoup`.
2. **Limpeza do conteúdo HTML**, removendo scripts, estilos e elementos desnecessários.
3. **Envio do texto** ao modelo de linguagem hospedado no **Azure OpenAI** via `langchain-openai`.
4. **Tradução automática** para o idioma desejado, retornando o resultado em formato *Markdown*.

---

## 🧩 Estrutura do Projeto

```bash
├── DIO_AI102_PROJETO1_TRADUCAO_DE_ARTIGOS.ipynb  # Notebook principal
├── README.md                                      # Este arquivo
```

---

## ⚙️ Dependências

O projeto requer as seguintes bibliotecas Python:

```bash
pip install requests beautifulsoup4 openai langchain-openai
```

---

## 💻 Execução

1. Clone este repositório:
   ```bash
   git clone https://github.com/<seu-usuario>/dio-ai102-projeto1-traducao-artigos.git
   cd dio-ai102-projeto1-traducao-artigos
   ```

2. Abra o notebook no **Google Colab** ou **Jupyter Notebook**.

3. Configure suas credenciais do **Azure OpenAI**:

   ```python
   client = AzureChatOpenAI(
       azure_endpoint="https://<seu-endpoint>.openai.azure.com/",
       api_key="SUA_CHAVE_API",
       api_version="2024-02-15-preview",
       deployment_name="gpt-4o-mini"
   )
   ```

4. Execute as células em sequência.

---

## 🧠 Principais Funções

### 🔹 `extract_text_from_url(url)`
Extrai e limpa o texto de uma página da web.

**Parâmetros:**
- `url` (str): endereço do artigo.

**Retorno:**  
Texto limpo e pronto para tradução.

---

### 🔹 `translate_article(text, language)`
Tradução do texto utilizando o modelo do **Azure OpenAI**.

**Parâmetros:**
- `text` (str): texto original a ser traduzido.  
- `language` (str): idioma de destino (exemplo: `'pt-br'`, `'english'`, `'spanish'`).

**Retorno:**  
Texto traduzido no formato *Markdown*.

---

## 🌐 Exemplo de Uso

```python
url = "https://dev.to/kenakamu/azure-open-ai-in-vnet-3alo"
text = extract_text_from_url(url)
translated = translate_article(text, "pt-br")

print(translated)
```

---

## 🧰 Tecnologias Utilizadas

- **Python 3.12+**
- **Requests** — para fazer requisições HTTP.
- **BeautifulSoup4** — para parsear e limpar HTML.
- **LangChain OpenAI** — integração simplificada com modelos do Azure OpenAI.
- **Azure OpenAI Service** — para tradução via modelos GPT.

---

## 🔐 Configuração do Azure OpenAI

Para rodar o projeto, é necessário:

1. Ter uma conta no **Azure** com acesso ao **Azure OpenAI**.  
2. Criar um **deployment** do modelo (por exemplo, `gpt-4o-mini`).  
3. Obter a **chave de API** e o **endpoint** do recurso.  
4. Inserir essas credenciais no trecho de código do cliente `AzureChatOpenAI`.

---

## 🧾 Licença

Este projeto é distribuído sob a licença **MIT**.  
Sinta-se livre para usar, modificar e compartilhar.

---

## ✨ Motivação

Projeto desenvolvido como parte do bootcamp **DIO - AI-102: Azure AI Engineer**.
