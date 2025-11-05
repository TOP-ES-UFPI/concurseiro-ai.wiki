## 1. Requisitos Funcionais
| ID | Descrição | Prioridade |
|----|------------|-------------|
| **RF01** | O sistema deve aplicar modelos de ML para recomendar questões personalizados. | Alta |
| **RF02** | O sistema deve permitir o cadastro e autenticação dos usuários. | Média |
| **RF03** | O sistema deve gerar relatórios individuais e consolidados sobre o progresso dos usuários . | Média |


## 2. Requisitos Não Funcionais
| ID | Descrição | Prioridade |
|----|------------|-------------|
| **RNF01** | O sistema deve ser desenvolvido como uma aplicação web responsiva (desktop e mobile). | Alta |
| **RNF02** | O tempo médio de resposta para recomendações deve ser inferior a **5 segundos**. | Alta |
| **RNF03** | O modelo de ML deve ser monitorado continuamente para detectar drift de dados, degradação de desempenho e anomalies. | Média |

## 3. Requisitos de Dados e ML
| ID | Descrição | Prioridade |
|----|------------|-------------|
| **RML01** | Os dados de entrada devem incluir a preferência do concursos e o desempenho do usuários. | Alta |
| **RML02** | O sistema deve permitir **retreinamento automático** com novos dados. | Média |
| **RML03** | Deve haver um pipeline de ML com etapas de **coleta, pré-processamento, treino e avaliação**. | Alta |


## 4. Critérios de Avaliação de Desempenho
- **Precisão do modelo**: ≥ 85% em validação cruzada.  
- **Tempo de resposta**: < 5 segundos para recomendações.  

## 📊 Métricas de Sucesso
- Engajamento dos usuários (tempo ativo e frequência de acesso).   
- Feedback positivo de professores e gestores sobre as recomendações.
