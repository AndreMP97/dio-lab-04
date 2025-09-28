# Projeto Azure Speech Studio e Language Studio

## Objetivo

Este projeto tem como objetivo a análise de voz e texto utilizando o [Speech Studio](https://speech.microsoft.com) e o [Language Studio](https://language.cognitive.azure.com).

## Projeto

- Acessar o [Portal da Azure](https://portal.azure.com)
  - Crie um recurso **Azure AI Search** com subscrição **Basic**
  - Crie um recurso **Azure AI Services**
  - Crie um recurso **Storage Account**
- No recurso criado do **Storage Account**, crie um container **coffeereviews**
  - Descarregue o [ficheiro](https://github.com/MicrosoftLearning/mslearn-ai-fundamentals/blob/main/data/knowledge/reviews.zip) do GitHub da Microsoft
  - Faça upload dos ficheiros `.docx` para o container
- Aceda ao recurso **AI Search** e importe os dados do container
- Realize pesquisas relacionadas ao ficheiros importados
- Documentar resultados na pasta `images/`.

## Resultados

- Reviews feitas em Chicago:
  ![Chicago](images/chicago.png)
- Reviews com sentimento negativo:
  ![Negative Sentiment](images/negativeSentiment.png)
