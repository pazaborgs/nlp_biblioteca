
# 📚 Sistema Inteligente de Classificação de Livros

## 📋 Sobre o Projeto

Este projeto foi desenvolvido durante meu estágio em Ciência de Dados na **UME dos Andradas II**. O objetivo foi modernizar a gestão do acervo da biblioteca escolar, buscando automatizar a classificação de gêneros literários do acervo.

Utilizando **Processamento de Linguagem Natural (NLP)** e **IA Generativa (LLMs)**, o sistema enriquece os dados dos livros (buscando sinopses na web) e os classifica automaticamente de acordo com o sistema de cores da biblioteca.
 
 - ex: Preto = Terror, Ouro = Imagéticos, Vermelho = Data Comemorativas...

## 🚀 Funcionalidades

-   **Enriquecimento de Dados:** Busca automática de sinopses via Web Scraping (DuckDuckGo) para livros que só tinham título e autor.
    
-   **Pipeline Decisão:** A classificação passa de 1 a 3 fases para ser realizada:
    
    1.  **Gatilhos Manuais:** Classificação instantânea por palavras-chave no título dos livros (ex: "Natal" -> Vermelho).
        
    2.  **Regra de Negócio:** Identificação de livros padrões imagéticos através de termos chaves na sinopse (ex: "Livro de Imagem" -> Ouro).
        
    3.  **IA Generativa:** Último caso, utiliza a API do **Google Gemini** para interpretar sinopses complexas e classificar subjetivamente usando as regras da biblioteca.
        
-   **Limpeza de Dados:** Scripts regex para padronização de títulos e remoção de duplicatas.
    

## 🛠️ Tecnologias Utilizadas

-   **Linguagem:** Python
    
-   **Manipulação de Dados:** Pandas
    
-   **IA & NLP:** Google Generative AI (Gemini 2.0 Flash), Regex
    
-   **Web Scraping:** DuckDuckGo Search (`ddgs`)
    
-   **Automação:** Google Colab / Jupyter Notebook
    

## 📊 Estrutura do Pipeline

1.  **Ingestão:** Leitura da base de dados escolar (`.csv`).
    
2.  **Pré-processamento:** Limpeza de ruídos nos títulos e autores.
    
3.  **Enriquecimento:** Agente de enriquece o conjunto com sinopses na web.
    
4.  **Classificação:** O livro passa por camadas de decisão (Lógica -> IA).
    
5.  **Output:** Geração de planilha Excel atualizada para a gestão escolar.
    

## 📦 Como Executar

1.  Clone o repositório:
    
    Bash
    
    ```
    git clone https://github.com/pazaborgs/nlp_biblioteca
    
    ```
    
2.  Instale as dependências:
    
    Bash
    
    ```
    pip install -r requirements.txt
    
    ```
    
3.  Configure sua API Key do Google Gemini no ambiente ou secrets.
    
4.  Execute o notebook na pasta `notebooks/`.
    

## 📢 Impacto

O projeto reduziu significativamente o tempo de catalogação de novos exemplares e permitiu a padronização do acervo existente. Por se tratar de um assunto bastante subjetivo, mais precisão e assistência especializada são necessárias para transformá-lo em um sistema de produção. Contudo, o protótipo já facilitou o acesso às obras e deu um passo importante na automatização do processo de gestão do acervo.


----------

👉🏼 **Autor:** Patrick Regis
🔗 **LinkedIn**: www.linkedin.com/in/patrickrgsanjos
