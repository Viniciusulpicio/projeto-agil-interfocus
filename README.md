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
- <img width="359" height="275" alt="image" src="https://github.com/user-attachments/assets/4b14171f-7851-40ed-a13d-fc95110e2a9f" />

- `analise_df.ipynb`: Análise exploratória de dados (EDA) para validação das hipóteses e entendimento das correlações.
- `modelo_preditivo.ipynb`: Processo de treinamento, comparação de algoritmos (Random Forest vs Gradient Boosting) e tunagem de hiperparâmetros.
- <img width="779" height="596" alt="image" src="https://github.com/user-attachments/assets/e3c38750-0fbb-4d2f-92c5-ba25adb2c1c2" />

- `testes_modelo.ipynb`: Contém o **Simulador de Risco Logístico**, uma interface interativa para testar o modelo com novos cenários.
- <img width="675" height="342" alt="image" src="https://github.com/user-attachments/assets/a1ffef0d-77f2-4cf8-a433-676474375d83" />

- `base_treinamento_logistica.csv`: Dataset gerado e utilizado para o treinamento.
- <img width="895" height="390" alt="image" src="https://github.com/user-attachments/assets/d65d794f-edf9-4f38-b818-75e56db28bf9" />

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
