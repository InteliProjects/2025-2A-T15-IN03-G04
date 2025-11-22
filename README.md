# Inteli - Instituto de Tecnologia e Liderança

<p align="center">
<a href= "https://www.inteli.edu.br/"><img src="assets/inteli.png" alt="Inteli - Instituto de Tecnologia e Liderança" border="0"></a>
</p>

# EAFITure

## Los Hermanos

## :student: Integrantes:

- <a href="https://www.linkedin.com/in/henrique-rodrigues-diniz-b7b011319/">Henrique Diniz</a>
- <a href="https://www.linkedin.com/in/gabriel-bartmanovicz/">Gabriel Bartmanovicz</a>
- <a href="https://www.linkedin.com/in/mariana-pereira-394280346/">Mariana Pereira</a>
- <a href="https://www.linkedin.com/in/paulo-vitor-barros-de-almeida/">Paulo Vitor</a>
- <a href="https://www.linkedin.com/in/lucas-pomin/">Lucas Pomin</a>
- <a href="https://www.linkedin.com/in/brenofgsilva/">Breno Silva</a>
- <a href="https://www.linkedin.com/in/isabela-pe%C3%A7anha-27b91a356/?originalSubdomain=br">Isabela Pecanha</a>

## :teacher: Professores:

### Orientador(a)

- <a href="https://www.linkedin.com/in/victorbarq/">Claudio Fernando André</a>

### Instrutores

- <a >Eduardo Moreira Fernandes</a>
- <a >Renato Penha</a>
- <a >Fernando Pizzo Ribeiro</a>
- <a >Guilherme Henrique de Oliveira Cestari</a>
- <a >Laíza Ribeiro Silva</a>

## 📝 Descrição

O projeto tem como objetivo desenvolver um modelo preditivo capaz de identificar, de forma antecipada, estudantes com risco de reprovação em um curso específico da Universidad EAFIT. O problema central é que, atualmente, muitos alunos só têm seu baixo desempenho identificado no final do semestre, quando já é tarde para intervenções eficazes. Isso leva a altas taxas de reprovação, aumento do risco de evasão e subaproveitamento dos recursos docentes.

A solução proposta é um sistema de análise preditiva que utiliza dados acadêmicos já disponíveis, como notas de provas parciais, quizzes, projetos, tempo de resolução das avaliações e informações demográficas, para calcular ao longo do semestre, a probabilidade de cada aluno ser aprovado ou reprovado. Diferente de uma análise estática ao final do curso, o modelo fará predições contínuas após cada evento avaliativo importante, permitindo detectar mudanças no desempenho e agir rapidamente.

## 📁 Estrutura de pastas

Dentre os arquivos presentes na raiz do projeto, definem-se:

- <b>readme.md</b>: arquivo que serve como guia e explicação geral sobre o projeto (o mesmo que você está lendo agora).

- <b>assets</b>: todas as imagens e mídias utilizadas nos notebooks e documentação são posicionadas aqui.

- <b>documents</b>: aqui estarão todos os documentos do projeto. Há também uma pasta denominada <b>extras</b> onde estão presentes documentos complementares.

- <b>notebooks</b>: todos os Jupyter Notebooks criados para desenvolvimento do projeto.

## Vídeo de Apresentação do Projeto

- [Link do Video](https://youtu.be/gLPT3TuLQmw)

## 💻 Execução dos projetos

Os notebooks foram desenvolvidos para serem executados em ambientes Jupyter Notebook, A seguir, estão as instruções para configurar o ambiente e executar os notebooks localmente.

### Requisitos
- Python 3.8 ou superior
- Jupyter Notebook ou Jupyter Lab
- Bibliotecas Python necessárias (listadas no arquivo notebooks/requirements.txt)
- Acesso ao Google Colab (opcional)
  
### Passos para execução localmente
1. Clone o repositório para sua máquina local:
  ```bash
  git clone https://github.com/Inteli-College/2025-2A-T15-IN03-G04.git
  cd 2025-2A-T15-IN03-G04
  ```

2. Crie e ative um ambiente virtual Python:
  ```bash
  python -m venv venv
  source venv/bin/activate  # No Windows, use: venv\Scripts\activate
  ```

3. Instale as dependências listadas no arquivo `requirements.txt`:
  ```bash
  pip install -r notebooks/requirements.txt
  ```

4. Navegue até a pasta `notebooks` e abra o arquivo desejado.

5. Execute as células do notebook sequencialmente para garantir o funcionamento correto.

> Certifique-se de que todas as dependências estão instaladas e que os arquivos necessários estão no local correto antes de executar o notebook.

## 🗃 Histórico de lançamentos

- 1.0.0 - 11/10/2024
  - [sprint 5] Lançamento da primeira versão do modelo preditivo com documentação: O grupo finalizou o desenvolvimento do modelo preditivo, integrando todas as etapas anteriores, desde a preparação dos dados até a avaliação dos modelos. A documentação foi concluída, incluindo todas as análises, gráficos e tabelas relevantes que ilustram o desempenho do modelo ao longo do tempo. Foram realizadas validações adicionais para garantir a robustez do modelo, e a equipe preparou uma apresentação detalhada para compartilhar os resultados com stakeholders. A versão final do modelo foi integrada em um front-end utilizando streamlit, permitindo uma interface amigável para usuários finais. A documentação final inclui todas as seções necessárias, desde a introdução até as conclusões e recomendações para futuras melhorias.
- 0.6.0 - 27/09/2024
  - [sprint 4] Comparação de modelos preditivos: O grupo avançou na comparação dos modelos preditivos desenvolvidos, utilizando métricas como AUC-ROC, precisão, recall e F1-score para avaliar o desempenho de cada algoritmo. Foram realizadas análises detalhadas das curvas ROC e das matrizes de confusão, permitindo identificar pontos fortes e fracos de cada modelo. A documentação foi enriquecida com gráficos comparativos e tabelas que ilustram o desempenho dos modelos ao longo do tempo, além de discussões sobre possíveis melhorias e ajustes futuros.

- 0.3.1 - 12/09/2024
  - [sprint 3] Preparação de dados e modelo preditivo preliminar: O grupo avançou com a primeira modelagem preditiva, aplicando três algoritmos distintos: regressão logística, KNN e decision tree. Foram definidas séries temporais para acompanhamento contínuo dos estudantes (semanas 4, 8, 12 e 15) e realizadas escolhas de features relevantes para a construção dos modelos. A avaliação dos modelos foi realizada por meio de matrizes de confusão e das métricas Recall, Precision e F-Score, permitindo analisar o desempenho de cada algoritmo ao longo das semanas e identificar evolução, especialmente no modelo de regressão logística. A documentação foi enriquecida com tabelas, gráficos e análises que registram o comportamento dos modelos, destacando a área de falsos positivos e servindo de base para ajustes em sprints futuras.

- 0.1.3 - 29/08/2025
  - [sprint 2] Análise exploratória e levantamento de hipóteses: O grupo avançou com a exploração e preparação dos dados, realizando estatística descritiva, identificação de variáveis numéricas e categóricas, criação de visualizações gráficas, além do tratamento de *missing values* e outliers, normalização e codificação. Também foram levantadas três hipóteses iniciais relacionadas ao problema. Na parte estatística, foram aplicados testes de normalidade em variáveis quantitativas, analisados histogramas e comparados média e mediana, complementando com o processo de escalonamento (padronização/normalização) e a apresentação de equações, tabelas e visualizações. Além disso, a documentação foi enriquecida com a seção 4.1.7, incluindo Mapas de Jornada do Usuário que descrevem personas, cenários e a utilização do modelo preditivo.

- 0.1.3 - 16/08/2025
  - [sprint 1] Documentação de entendimento do negócio: compreensão do problema, das personas, do posicionamento da Universidade EAFIT e das oportunidades para a aplicação de modelos preditivos para identificar antecipadamente estudantes em risco de reprovação. 

## 📋 Licença/License

<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1"><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1"><p xmlns:cc="http://creativecommons.org/ns#" xmlns:dct="http://purl.org/dc/terms/"><a property="dct:title" rel="cc:attributionURL" href="https://github.com/Inteli-College/2025-2A-T15-IN03-G04">EAFITure</a> by <a rel="cc:attributionURL dct:creator" property="cc:attributionName" >Inteli, <a href="https://www.linkedin.com/in/brenofgsilva/">Breno Silva</a>, <a href="https://www.linkedin.com/in/gabriel-bartmanovicz/">Gabriel Bartmanovicz</a>, <a href="https://www.linkedin.com/in/henrique-rodrigues-diniz-b7b011319/">Henrique Diniz</a>, <a href="https://www.linkedin.com/in/isabela-pe%C3%A7anha-27b91a356/?originalSubdomain=br">Isabela Pecanha</a>, <a href="https://www.linkedin.com/in/lucas-pomin/">Lucas Pomin</a>, <a href="https://www.linkedin.com/in/mariana-pereira-394280346/">Mariana Pereira</a>, <a href="https://www.linkedin.com/in/paulo-vitor-barros-de-almeida/">Paulo Vitor</a> is licensed under <a href="http://creativecommons.org/licenses/by/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">Attribution 4.0 International</a>.</p>
