# 📚 Sistema Inteligente de Classificação de Livros

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](<[COLE_AQUI_A_URL_DO_SEU_COLAB](https://colab.research.google.com/drive/1MmDDh5LYc2fZKslsrbpZTeT0DYCeNYJS?usp=sharing)>)

## 📋 Sobre o Projeto

Este projeto foi desenvolvido durante o estágio em Ciência de Dados na UME dos Andradas II. O objetivo central é modernizar e automatizar a gestão do acervo da biblioteca escolar, substituindo a triagem manual por um fluxo inteligente e escalável.

Utilizando Processamento de Linguagem Natural (NLP) e IA Generativa (LLMs), o sistema atua em duas frentes: enriquece o banco de dados buscando sinopses na internet e, em seguida, utiliza inteligência artificial para ler esses resumos e classificar os livros automaticamente de acordo com o sistema de cores da biblioteca (ex: Preto = Terror, Ouro = Imagéticos, Vermelho = Datas Comemorativas).

A aplicação foi desenhada para ser 100% cloud-native. Ela se conecta diretamente ao Google Sheets para leitura e escrita, eliminando a necessidade de arquivos locais e garantindo a adequação à LGPD quanto à privacidade dos dados escolares.

## 🚀 Funcionalidades

- **☁️ Integração Cloud:** Leitura e gravação direta em planilhas do Google Sheets utilizando a autenticação nativa do Google Workspace.

- **🔍 Enriquecimento de Dados Automático:** Rotinas de Web Scraping via DuckDuckGo para localizar e extrair sinopses de livros que possuíam apenas metadados básicos (título e autor).

- **🤖 Classificação Direta via LLM:** O coração do sistema. As obras processadas são enviadas diretamente para a API do Google Gemini (modelo Flash Lite, otimizado para alta velocidade e eficiência de custo), que interpreta o contexto da sinopse e define a cor correta baseada nas regras de negócio da biblioteca.

- **🔄 Sincronização Inteligente:** Atualização contínua da base principal na nuvem e geração automática de abas de controle (ex: Novos_Classificados) para facilitar a auditoria do bibliotecário.

## 🛠️ Tecnologias Utilizadas

**Linguagem & Ambiente**

- Python 3
- Google Colab (Jupyter Notebook)

**Manipulação de Dados & Integração**

- pandas
- gspread e gspread-dataframe (Integração Google Sheets)

**Inteligência Artificial & Web Scraping**

- Google Generative AI SDK (Gemini Flash Lite)
- ddgs (DuckDuckGo Search)
- nltk e Expressões Regulares (re) para higienização de texto

## 📊 Arquitetura do Pipeline

O fluxo de processamento ocorre nas seguintes etapas contínuas:

1. Ingestão: Conexão autenticada e extração dinâmica da base de dados direto da planilha escolar.
2. Pré-processamento: Limpeza de ruídos textuais (padronização de caracteres) e remoção de duplicatas.
3. Enriquecimento: Agente de busca na web recupera resumos literários para os itens incompletos.
4. Classificação Generativa: O LLM avalia os metadados e a sinopse recém-adquirida, devolvendo a categoria exata (cor).
5. Output: Sincronização dos resultados de volta para o Google Sheets, separando os novos itens classificados do acervo histórico.

## 📦 Como Executar

    Nota: Por questões de segurança e proteção de dados (LGPD), o banco de dados oficial da escola não está incluso neste repositório. O script está preparado para ser executado apontando para a sua própria planilha de testes.

1. Clone este repositório:

   ```bash
   git clone https://github.com/pazaborgs/book_genre_classifier_V1
   ```

2. Instale as dependências (se for rodar localmente):
   ```bash
   pip install -r requirements.txt
   ```
3. **Configuração no Google Colab:**
   - Adicione a sua chave de API na aba _Secrets_ (chavezinha lateral) com o nome `GEMINI_API_KEY` e ative o acesso ao notebook.
   - Insira a URL da sua planilha do Google Sheets no local indicado no código.
4. Execute as células. Um pop-up solicitará permissão para acessar o seu Google Drive/Sheets.

## 📢 Impacto

O projeto transformou um gargalo administrativo em um processo ágil. O tempo dedicado à catalogação de novos exemplares foi reduzido drasticamente, permitindo a rápida padronização de um acervo histórico. Dada a subjetividade inerente à literatura, a ferramenta atua como um poderoso assistente de triagem de primeira linha para o corpo docente, democratizando o acesso organizado às obras e inserindo automação inteligente na gestão da educação pública.

---

👉🏼 Autor: Patrick Regis

🔗 **LinkedIn:** [patrickrgsanjos](https://www.linkedin.com/in/patrickrgsanjos)
