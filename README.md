# Modelo Preditivo de Confirmação de Visitas - Projeto Ágil Interfocus

Este projeto utiliza Machine Learning para prever a probabilidade de ausência em visitas técnicas (no-show). O objetivo principal é identificar visitas de alto risco para que a equipe de logística possa priorizar contatos de confirmação, reduzindo custos operacionais e otimizando a agenda dos técnicos.

## Objetivo do Projeto

Desenvolver um MVP (Produto Mínimo Viável) capaz de:
- Analisar dados históricos de agendamentos.
- Identificar padrões que levam à ausência do cliente (tipo de serviço, clima, histórico, etc.).
- Prever a probabilidade de ausência para novos agendamentos.
- Fornecer uma interface de simulação para tomada de decisão em tempo real.

## Tecnologias Utilizadas

- **Linguagem:** Python 3
- **Bibliotecas de Data Science:** 
  - [Pandas](https://pandas.pydata.org/) & [NumPy](https://numpy.org/) para manipulação de dados.
  - [Scikit-learn](https://scikit-learn.org/) para criação e treinamento do modelo de Machine Learning.
- **Visualização:**
  - [Matplotlib](https://matplotlib.org/) & [Seaborn](https://seaborn.pydata.org/) para análise exploratória.
- **Interface/MVP:**
  - [IPyWidgets](https://ipywidgets.readthedocs.io/) para a criação do simulador interativo no Jupyter Notebook.
- **Persistência:**
  - [Joblib](https://joblib.readthedocs.io/) para salvar e carregar o modelo treinado.

## Estrutura do Projeto

- `db_simulado.ipynb`: Script para geração de dados sintéticos (5.000 registros) com lógica de probabilidade baseada em variáveis reais.
- <img width="459" height="338" alt="image" src="https://github.com/user-attachments/assets/fd2eacd8-8131-438f-9e02-2c3debbdf443" />

- `analise_df.ipynb`: Análise exploratória de dados (EDA) para validação das hipóteses e entendimento das correlações.
- `modelo_preditivo.ipynb`: Processo de treinamento, comparação de algoritmos (Random Forest vs Gradient Boosting) e tunagem de hiperparâmetros.
- <img width="572" height="284" alt="image" src="https://github.com/user-attachments/assets/10e8417e-32e1-4fc4-b8cc-ad04a66bf8df" />
- <img width="496" height="338" alt="image" src="https://github.com/user-attachments/assets/7aa16fe1-97a6-46a7-ae6c-7b402d24c1b4" />

- `testes_modelo.ipynb`: Contém o **Simulador de Risco Logístico**, uma interface interativa para testar o modelo com novos cenários.
- <img width="254" height="158" alt="image" src="https://github.com/user-attachments/assets/8dfb9153-2afd-417b-8ead-d8a5ae25e2d0" />

- `base_treinamento_logistica.csv`: Dataset gerado e utilizado para o treinamento.
- <img width="532" height="290" alt="image" src="https://github.com/user-attachments/assets/152ce72a-a514-4d0f-b1da-0c232e6f8f07" />

- `modelo_visitas_final.joblib`: O modelo treinado e pronto para produção.

## O Modelo

O modelo final foi treinado utilizando o algoritmo **Gradient Boosting**, alcançando métricas de desempenho sólidas para identificar o comportamento de ausência.

**Variáveis consideradas:**
- Tipo de Serviço (Instalação, Reparo, Manutenção)
- Perfil do Cliente (PF ou PJ)
- Histórico de faltas nos últimos 15 dias
- Condições climáticas (Ensolarado, Nublado, Chuvoso, Tempestade)
- Dia da semana

## Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/Viniciusulpicio/projeto-agil-interfocus.git
   ```
2. Instale as dependências:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn joblib ipywidgets
   ```
3. Para testar o simulador, abra o arquivo `testes_modelo.ipynb` em um ambiente Jupyter (ou Google Colab) e execute as células para interagir com a interface.

---
*Este projeto faz parte de uma iniciativa de otimização logística e inteligência de dados.*
