# Cotacoes-databricks-airflow

🚀 Pipeline de Dados para Cotações Financeiras

Este projeto implementa um pipeline completo de engenharia de dados para capturar, processar e automatizar cotações diárias de moedas (USD, EUR e GBP), aplicando boas práticas de ETL/ELT, automação e integração de dados.

📋 Objetivo

Criar um fluxo automatizado, escalável e confiável para:

Capturar cotações diárias de moedas.

Processar e padronizar os dados.

Exportar relatórios versionados.

Distribuir resultados de forma automática via Slack.

🏗️ Arquitetura do Projeto
Airflow (orquestração)
    |
    v
Databricks Notebooks (extração e transformação)
    |
    v
CSV Versionado (armazenamento)
    |
    v
Slack (notificação/relatórios)

Etapas

Extração (Extract):
Orquestração com Apache Airflow, que agenda e aciona notebooks no Databricks para coleta diária das cotações.

Transformação (Transform):
Notebooks processam, limpam e padronizam os dados, realizando conversão de tipos e cálculo de métricas financeiras relevantes.

Carga (Load):
Exportação automática para relatórios CSV versionados e armazenados de forma segura para análise histórica.

Automação e Distribuição:
Integração com Slack para envio dos relatórios em tempo real, garantindo acesso rápido às informações.

🔑 Diferenciais Técnicos

Pipelines escaláveis orquestrados com Airflow.

Processamento distribuído confiável via Databricks.

Automação end-to-end eliminando tarefas manuais.

Transformações robustas com foco em qualidade e integridade dos dados.

🛠️ Tecnologias Utilizadas

Apache Airflow
 – Orquestração de workflows.

Databricks
 – Processamento distribuído e notebooks.

Python
 – Automação e transformação dos dados.

Slack API
 – Integração para envio de relatórios.

CSV – Armazenamento dos relatórios versionados.

📂 Estrutura do Repositório
📁 airflow_dags/       # DAGs do Airflow
📁 databricks_notebooks/ # Notebooks de extração/transformação
📁 data/               # Relatórios CSV gerados

⚙️ Como Executar o Projeto

Clone o repositório

git clone (https://github.com/Lunasamueel/Cotacoes-databricks-airflow.git)
cd Cotacoes-databricks-airflow


Configure as credenciais para APIs de cotação e Slack (exemplo: variáveis de ambiente ou arquivo .env).

Execute os pipelines

Suba o Airflow localmente ou no ambiente desejado.

Configure a DAG para acionar os notebooks no Databricks.

Verifique os relatórios gerados em data/ e as notificações no Slack.

📈 Resultados

Pipeline automatizado rodando diariamente.

Relatórios CSV versionados com histórico de cotações.

Notificações automáticas no Slack para acompanhamento.

📄 Licença

Este projeto é distribuído sob a licença MIT. Consulte o arquivo LICENSE
 para mais informações.
