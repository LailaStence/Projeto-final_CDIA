# Projeto Final - Bootcamp CDIA  
## Sistema de Manutenção Preditiva com Dados IoT  

### 🎯 Objetivo  
Este projeto tem como objetivo desenvolver um **sistema de manutenção preditiva** para máquinas industriais, utilizando dados de sensores IoT.  
As principais metas são:  
- Prever falhas em equipamentos.  
- Classificar o tipo de falha (problema multiclasse/multirrótulo).  
- Extrair insights e gerar visualizações para apoiar a análise.  

---

### 📂 Estrutura do Projeto  
- `PF_B_CDIA.ipynb` → Notebook principal com todo o pipeline.  
- `data/bootcamp_train.csv` → Dados de treino.  
- `data/bootcamp_test.csv` → Dados de teste.  

---

### 🛠️ Tecnologias Utilizadas  
- **Python 3**  
- **Bibliotecas**:  
  - pandas, numpy  
  - matplotlib, seaborn  
  - scikit-learn  
  - XGBoost  

---

### 🚀 Pipeline do Projeto  
1. **Carregamento e análise exploratória dos dados (EDA)**  
   - Verificação de tipos, estatísticas descritivas e distribuição de classes.  

2. **Pré-processamento**  
   - Normalização e padronização de atributos.  
   - Codificação de variáveis categóricas.  
   - Separação treino/teste.  

3. **Treinamento de modelos**  
   - Random Forest  
   - XGBoost  
   - MultiOutputClassifier  

4. **Avaliação de desempenho**  
   - Classification Report  
   - Matriz de Confusão  
   - ROC e AUC  

5. **Visualizações e insights**  
   - Gráficos de distribuição.  
   - Curvas ROC.  
   - Importância das variáveis.  

---


### ▶️ Como Executar  
1. Clone este repositório:  
   ```bash
   git clone https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
   cd SEU_REPOSITORIO

   ### 👩‍💻 Autor
**Laila Michely Stence**  
Bootcamp de Ciência de Dados e IA – 2025

### P.S: Apesar de ser projeto final, confeso que foi o meu primeiro projeto desta proporção de tamanho e complexidade na área de dados!
